# Sonarr Integration

## Overview

iplayer-arr presents **two API faces** to Sonarr, both served from the same instance on the same port:

| Role | Protocol | Purpose |
|------|----------|---------|
| **Indexer** | Newznab | Sonarr searches for episodes via the Newznab API; iplayer-arr queries the BBC iPlayer catalogue and returns results as standard Newznab RSS |
| **Download Client** | SABnzbd | Sonarr sends download requests via the SABnzbd API; iplayer-arr handles the actual HLS stream capture and remux |

You need to add iplayer-arr **twice** in Sonarr -- once as an indexer and once as a download client. Both use the same API key, which is auto-generated on first run.

Your API key is available from the **Config** page or the **Setup Wizard**.

![Setup Wizard](images/02-setup-wizard-sonarr.png)

---

## Volume Setup (Read This First)

iplayer-arr downloads files to `/downloads` **inside its own container**. Sonarr has to be able to see those exact same files at the exact same path inside **its** container, otherwise imports will fail with:

> Import failed, path does not exist or is not accessible by Sonarr: /downloads/...

The fix is to map both containers to the same host folder. Two common approaches:

### Option A: Same container path, same host folder (simplest)

```bash
# iplayer-arr
-v /mnt/media/downloads:/downloads

# sonarr
-v /mnt/media/downloads:/downloads
```

Both containers see the file at `/downloads/Show.Name.../` and Sonarr imports cleanly.

### Option B: Different container path via DOWNLOAD_DIR

If your Sonarr container already uses a different path (e.g. `/sonarr_dl`) and you'd rather not change it, set `DOWNLOAD_DIR` on iplayer-arr to match:

```bash
# iplayer-arr
-e DOWNLOAD_DIR=/sonarr_dl
-v /mnt/media/downloads:/sonarr_dl

# sonarr
-v /mnt/media/downloads:/sonarr_dl
```

iplayer-arr will write to (and tell Sonarr about) `/sonarr_dl` instead of `/downloads`.

### Option C: Remote Path Mapping in Sonarr

If you can't align the paths, Sonarr supports translating them at import time. Go to **Settings > Download Clients > Remote Path Mappings** and add a mapping from iplayer-arr's path to Sonarr's. This works but is the most fiddly option and is usually unnecessary.

> **Key point:** Both containers must resolve the download path to the **same host folder**, and the Sonarr container's `PUID`/`PGID` must be able to read files written by iplayer-arr.

---

## Adding as Indexer

1. In Sonarr, go to **Settings > Indexers**
2. Click **+** then select **Newznab** (under "Custom")
3. Fill in the fields:

| Field | Value |
|-------|-------|
| Name | `iplayer-arr` (or any label you prefer) |
| URL | `http://<iplayer-arr-host>:8191/newznab/api` |
| API Key | Your API key from the Config page |
| Categories | `5000` (TV) |

4. Click **Test** to verify the connection
5. Click **Save**

> Replace `<iplayer-arr-host>` with the hostname or IP address where iplayer-arr is running. If Sonarr and iplayer-arr are in the same Docker network, use the container name.

---

## Adding as Download Client

1. In Sonarr, go to **Settings > Download Clients**
2. Click **+** then select **SABnzbd**
3. Fill in the fields:

| Field | Value |
|-------|-------|
| Name | `iplayer-arr` |
| Host | `<iplayer-arr-host>` |
| Port | `8191` |
| URL Base | `/sabnzbd` |
| API Key | Your API key from the Config page |
| Category | `sonarr` |

4. Click **Test** to verify the connection
5. Click **Save**

![Sonarr Setup](images/02-setup-wizard-sonarr.png)

---

## How It Works

Once both are configured, the flow is:

1. **Search** -- Sonarr queries the Newznab endpoint for available episodes
2. **Catalogue lookup** -- iplayer-arr searches the BBC iPlayer API (IBL) and returns matching results as Newznab-compatible RSS
3. **Download request** -- Sonarr picks a result and sends a download command via the SABnzbd API
4. **Stream capture** -- iplayer-arr downloads the HLS stream from BBC iPlayer and remuxes it with ffmpeg into a standard media file
5. **Import** -- Sonarr detects the completed file in `/downloads` and imports it into your library

---

## Troubleshooting

### No results returned

Check the **System** page in iplayer-arr for geo status. BBC iPlayer content is geo-restricted to the UK. If the status shows geo-blocked, you need a UK-based connection (VPN or proxy) for the container to reach BBC servers.

### Connection refused

- Verify the iplayer-arr container is running (`docker ps`)
- Check the port is accessible from the Sonarr container (network/firewall)
- If using Docker networks, ensure both containers can reach each other

### "Test failed" in Sonarr

- Double-check the API key matches exactly -- copy it from the iplayer-arr Config page
- For the indexer, ensure the URL ends with `/newznab/api`
- For the download client, ensure the URL Base is `/sabnzbd`
- Check iplayer-arr logs for any errors during the test request
