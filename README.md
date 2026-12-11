<p align="center"><img src="assets/logo.jpeg" alt="Prio Local" width="160" style="border-radius: 24px;" /></p>

# Prio Local

A surgical, LAN-first fork of [rooday/prio](https://github.com/rooday/prio) designed to make self-hosting Prio + TaskChampion work out of the box on a private network—no public domain, external reverse proxy, or Let's Encrypt setup required.

## What's Different from Upstream

* **Single-file `compose.yaml`:** Embeds Caddy directly inside `compose.yaml` (no external `Caddyfile`). Serves `prio-web` over self-signed HTTPS on port `8443` (required by browser `navigator.locks`) and TaskChampion sync over plain HTTP on port `8086` for LAN mobile clients.
* **LAN-friendly Android APK:** Allows cleartext HTTP on LAN and makes the **Sync server URL** editable right on the Join confirmation screen—no manual Base64 key editing required.
* **Rolling APK Releases:** GitHub Actions automatically publishes the latest `arm64-v8a` APK to a permanent release link.
* **Optional REST API Bridge:** Includes an opt-in Taskwarrior 3 + Python sidecar (`--profile api`) inside the same `compose.yaml` for [n8n](https://n8n.io/) and custom automations.

---

## 1. Deploy the Server

Requires **Docker Compose v2.23.1+** (for inline `configs:`).

### Option A: Docker Compose (CLI)

1. Download [`compose.yaml`](./compose.yaml).
2. *(ARM64 hosts like Raspberry Pi / Orange Pi)* Uncomment `platform: linux/amd64` under `web:` if upstream does not publish an `arm64` image.
3. Start the stack with your host's LAN IP:
   ```bash
   LAN_IP=192.168.1.50 docker compose up -d
   ```

### Option B: Portainer

1. Create a new **Stack** and paste the contents of [`compose.yaml`](./compose.yaml) into the **Web editor**.
2. *(ARM64 hosts)* Uncomment `platform: linux/amd64` under `web:`.
3. Under **Environment variables**, add:
   * `LAN_IP` = `<your-server-lan-ip>` (e.g., `192.168.1.50`)
4. Click **Deploy the stack**.

### Verify Deployment

* **Web app:** `https://<LAN_IP>:8443` *(accept the self-signed certificate warning once)*
* **Sync endpoint:** `http://<LAN_IP>:8086/sync` *(should return `TaskChampion sync server`)*

---

## 2. Pair the Android App

1. Download and install the latest APK on your phone:
   * **[Download `prio-arm64-v8a.apk` (Latest Release)](https://github.com/sonichulabs/prio-local/releases/download/latest/prio-arm64-v8a.apk)**
2. Open `https://<LAN_IP>:8443` in your desktop browser, create a new sync key, and copy the `prio1:` key (or display the QR code).
3. In the Android app, tap **Join with existing key** and paste/scan the key.
4. On the confirmation screen, the app automatically switches `https://<LAN_IP>:8443/sync` to `http://<LAN_IP>:8086/sync` for LAN sync. *(If you changed the ports in `compose.yaml`, you can edit the **Sync server URL** field here.)*
5. Tap **Join**.

> **Locking down new clients:** Once all of your devices are paired, change `CREATE_CLIENTS=true` to `CREATE_CLIENTS=false` in `compose.yaml` and redeploy.

---

## 3. Optional REST API Bridge (n8n / Scripts)

TaskChampion sync servers only store encrypted blobs. If you want n8n or local scripts to read, add, or complete tasks, `compose.yaml` includes an optional `api` sidecar that runs Taskwarrior 3 behind a tiny Python HTTP server on port `8087`.

> **Privacy note:** Enabling the `api` profile stores your encryption secret in the container's environment so the bridge can decrypt and sync tasks on your LAN. Keep port `8087` private to your local network.


### Step 1: Generate a Taskwarrior-compatible `prio1:` key

Prio generates 32 random binary bytes for its encryption secret, whereas Taskwarrior 3.x reads `sync.encryption_secret` as a literal UTF-8 string. To sync both Prio clients and the REST API bridge (`taskwarrior 3.5+`) to the same vault, generate a key backed by a 32-character ASCII hex secret:

```bash
python3 -c '
import base64, json, secrets, uuid
c = str(uuid.uuid4())
raw = secrets.token_hex(16)  # 32 ASCII bytes
s = base64.urlsafe_b64encode(raw.encode()).decode().rstrip("=")
u = "https://<LAN_IP>:8443/sync"
key = "prio1:" + base64.urlsafe_b64encode(json.dumps({"u": u, "c": c, "s": s}, separators=(",", ":")).encode()).decode().rstrip("=")
print("PRIO_CLIENT_ID=" + c)
print("PRIO_ENCRYPTION_SECRET=" + raw)
print("PRIO_KEY=" + key)
'
```

Save all three values in your password manager:
* Set `PRIO_CLIENT_ID` and `PRIO_ENCRYPTION_SECRET` in `.env` (or Portainer).
* Join both the web app and Android app using `PRIO_KEY`.


### Step 2: Enable the `api` profile

Add these variables to your `.env` file (or Portainer **Environment variables**):

```env
LAN_IP=192.168.1.50
PRIO_CLIENT_ID=<value_of_c_from_step_1>
PRIO_ENCRYPTION_SECRET=<value_of_s_from_step_1>
PRIO_API_TOKEN=<any-random-password-you-create>
```

> **Note:** `PRIO_API_TOKEN` is a separate secret password you invent to protect the REST API (do **not** paste your `prio1:` key here). You can generate one with `openssl rand -hex 24`.

* **Docker Compose:**
  ```bash
  docker compose --profile api up -d
  ```
* **Portainer:** Add `COMPOSE_PROFILES=api` to **Environment variables** and click **Update the stack**.

### Step 3: API Endpoints

Authenticate every request with the header `Authorization: Bearer <PRIO_API_TOKEN>`.

| Method | Endpoint | Description | Body |
| :--- | :--- | :--- | :--- |
| `GET` | `http://<LAN_IP>:8087/tasks` | Syncs and returns all pending tasks as JSON | — |
| `POST` | `http://<LAN_IP>:8087/tasks` | Adds a task and syncs | `{"description": "Buy milk", "project": "home", "tags": ["errands"], "due": "2026-12-31"}` |
| `POST` | `http://<LAN_IP>:8087/tasks/<uuid>/done` | Marks a task complete and syncs | — |

**Example (`curl`):**
```bash
curl -X POST [http://192.168.1.50:8087/tasks](http://192.168.1.50:8087/tasks) \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"description": "Check homelab backups", "project": "homelab", "tags": ["ops"]}'
```

---

## Credits & Upstream

All core functionality belongs to [rooday/prio](https://github.com/rooday/prio) and [GothenburgBitFactory/taskchampion-sync-server](https://github.com/GothenburgBitFactory/taskchampion-sync-server). This fork keeps changes isolated to `compose.yaml`, the Android manifest/join screen, and the APK release workflow so upstream updates remain easy to pull in.
