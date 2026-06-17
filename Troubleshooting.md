# Troubleshooting

Common problems and their solutions.

---

## Sonarr says "No files found are eligible for import" or "path does not exist"

This is almost always a volume mount mismatch. iplayer-arr finished the download, but Sonarr is looking for the file at a path it can't see.

1. **Confirm the file actually exists** on the host. SSH to the Docker host and check the folder iplayer-arr wrote to. If the `.mp4` is there, the download worked and the problem is purely how Sonarr sees the path.
2. **Check both containers' bind mounts:**
   ```bash
   docker inspect iplayer-arr --format '{{json .HostConfig.Binds}}' | jq
   docker inspect sonarr --format '{{json .HostConfig.Binds}}' | jq
   ```
   Both containers must map the **same host path** to a container path they each understand. Sonarr doesn't care what the container path is called, but it has to be able to reach the file.
3. **Check permissions.** Sonarr's `PUID`/`PGID` must be able to read files written by iplayer-arr's `PUID`/`PGID`. Mismatched UIDs or a restrictive `UMASK` can block imports even when the path is correct.

See [[Sonarr Integration#volume-setup-read-this-first]] for the three supported volume layouts (matching paths, `DOWNLOAD_DIR` override, or Sonarr Remote Path Mapping).

> **Reference:** [Issue #25](https://github.com/Will-Luck/iplayer-arr/issues/25) was a typical instance of this. Both containers mounted the same host folder, but iplayer-arr exposed it as `/downloads` while Sonarr exposed it as `/sonarr_dl`, so Sonarr couldn't find the files at the path iplayer-arr reported.

---

## "Geo-blocked" / "BBC iPlayer content unavailable"

BBC iPlayer is only available from UK IP addresses.

1. Open the **System** page and check the geo status indicator.
2. If you are **not using a VPN**: iPlayer requires a UK IP. You will need to route traffic through a UK-based VPN to use iplayer-arr.
3. If you **are using a VPN**: verify the VPN tunnel is actually connected.
   - Check container logs for a successful WireGuard handshake or OpenVPN connection.
   - `docker logs <container>` should show the tunnel coming up without errors.
4. After fixing the VPN connection, return to the **System** page and re-check geo status.

### Geo check fails while the VPN tunnel is connected (DNS)

If the tunnel shows a successful handshake but the geo check still fails, and the logs show name-resolution errors such as `lookup open.live.bbc.co.uk on 127.0.0.1:53: server misbehaving` (or `Could not resolve host`), the container cannot resolve hostnames. That is a DNS problem, not a geo problem, even though the geo indicator reports it as blocked.

This is common with provider WireGuard configs. Many include a `DNS =` line pointing at resolvers that are only reachable inside the tunnel. The hotio base image's `VPN_NAMESERVERS=wg` default copies that `DNS =` line into the container's resolver, so lookups fail until the tunnel is actually carrying traffic.

Fix: set `VPN_NAMESERVERS` to a public resolver and recreate the container:

```
-e VPN_NAMESERVERS=1.1.1.1
```

(`8.8.8.8` or `auto` also work.) Then return to the **System** page and re-check.

To confirm it is DNS rather than a tunnel or geo fault, the network diagnostic prints the active resolver and per-host lookup results (swap in your API key from the **Config** page):

```
curl -s 'http://localhost:8191/api/diag/network?apikey=YOUR_API_KEY'
```

If the raw `1.1.1.1` TCP check passes but every hostname lookup fails, the cause is purely DNS.

---

## Container exits at startup with `[VPN] Not the right capabilities, add [--cap-add=NET_ADMIN] and remove [--privileged=true] if set!`

The container was started without the Docker capabilities required by WireGuard. The `NET_ADMIN` capability is mandatory whenever `VPN_ENABLED=true` — without it, the hotio `init-wireguard` service cannot create the `wg0` interface and s6 aborts the container. You'll see it loop through `init-setup` → `init-wireguard: starting` → capability error → container stop, followed by Docker restarting it on the `unless-stopped` policy.

Add these two flags to your `docker run`:

```
--cap-add=NET_ADMIN
--sysctl net.ipv4.conf.all.src_valid_mark=1
```

Or the Compose equivalent:

```yaml
cap_add:
  - NET_ADMIN
sysctls:
  - net.ipv4.conf.all.src_valid_mark=1
```

Also make sure you are **not** passing `--privileged=true`. The startup script explicitly refuses that combination — you want the narrow `NET_ADMIN` cap instead.

Full rationale and the complete env var list are on the [[VPN Configuration]] page.

---

## Container exits at startup with `[VPN] Configuration file [/config/wireguard/wg0.conf] was not found! Exiting...`

This means you set `VPN_ENABLED=true` but didn't tell the underlying hotio base image which WireGuard provider to use, so it gave up looking for a config file you never provided.

The fix depends on which provider you want to use.

### PIA (Private Internet Access)

You do **not** supply your own `wg0.conf`. The hotio base image generates a fresh one from PIA's API on every container start, but only if you also set `VPN_PROVIDER=pia` and your PIA credentials. Add these to your container:

```
-e VPN_ENABLED=true
-e VPN_PROVIDER=pia
-e VPN_PIA_USER=p1234567        # PIA username (starts with 'p')
-e VPN_PIA_PASS=your-password
-e VPN_PIA_PREFERRED_REGION=uk  # optional but recommended
```

See [[VPN Configuration]] for the full PIA env var list, region options, and port forwarding.

### Other providers (Mullvad, ProtonVPN, your own WireGuard endpoint)

Drop a working `wg0.conf` into the `/config/wireguard/` directory of your config volume. The file must contain a complete `[Interface]` and `[Peer]` section with valid keys, addresses, and a UK endpoint.

> **Do NOT create an empty `wg0.conf` with `touch` to "fix" the error.** The container will start successfully but the wg0 interface will come up with no peer configured, the in-container DNS resolver (unbound) will fail to forward queries, and you will see follow-up errors like `dial tcp: lookup open.live.bbc.co.uk on 127.0.0.1:53: server misbehaving`. The startup error is signalling that you need a real config or a provider, not a placeholder.

### Verifying the fix

A healthy first run with PIA should log this sequence before iplayer-arr itself starts:

```
[PIA] Fetching certificate...
[PIA] Fetching regions data...
[PIA] Picking random region [uk].
[PIA] Found server [...].
[PIA] Fetching WireGuard config...
[PIA] WireGuard config written to [/config/wireguard/wg0.conf].
[VPN] Performing internet connectivity tests, please wait...
[VPN] [IPV4] Successfully connected.
```

If you see `[PIA] Something went wrong fetching WireGuard config!`, your username or password is wrong. If you see no `[PIA]` lines at all, `VPN_PROVIDER=pia` is still missing.

---

## "ffmpeg not found"

The official GHCR image ships with ffmpeg pre-installed. This error typically appears when running a custom-built image or a bare binary.

- If building your own image, ensure ffmpeg is installed in the final stage.
- Check the **System** page for the detected ffmpeg path and version.

---

## No search results

- **Check geo status first.** Geo-blocked connections return empty results silently.
- BBC content availability changes frequently. A programme that was available yesterday may have been removed.
- Some programmes are not available on iPlayer at all (e.g. rights-restricted content).

---

## Sonarr shows "Connection refused" or "Test failed"

1. Verify the container is running: `docker ps | grep iplayer-arr`
2. Confirm the published port matches what Sonarr is configured to connect to.
3. Verify the API key on the iplayer-arr **Config** page matches the key entered in Sonarr's indexer/download client settings.
4. If running inside a VPN container with a kill switch, ensure `WEBUI_PORTS` includes `8191/tcp` so the web UI and API remain reachable.

---

## Downloads stuck or not progressing

1. Check the **Logs** page for error messages.
2. Verify ffmpeg is available (see the **System** page).
3. Check available disk space on the **System** page under the Storage section.
4. BBC streams can temporarily fail. Downloads retry automatically with exponential backoff (v1.1.3+), so a brief stall may resolve itself. If it persists, check the logs for repeated errors.

---

## Truncated or corrupt downloads

If a download file is present but shorter than expected, the download was interrupted mid-stream (network drop, BBC server timeout, or container restart).

From v1.1.3 onwards, iplayer-arr rejects truncated downloads automatically by comparing the downloaded file size against the expected duration. A truncated file is removed and the download is retried with backoff. If you see `truncated download rejected` in the logs, this is working as intended - the retry will re-fetch the full file.

On older versions, truncated files could be passed to Sonarr as complete. If Sonarr reports a file with unexpectedly low quality or short duration, delete the downloaded file and trigger a re-grab from Sonarr.

---

## Episode numbering mismatch

BBC episode numbering does not always match TheTVDB. If Sonarr is grabbing the wrong episodes:

1. Open the **Overrides** page in iplayer-arr.
2. Add a series or episode offset to correct the numbering for the affected programme.
3. See [[Episode Overrides]] for a detailed walkthrough.
