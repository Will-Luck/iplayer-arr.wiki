# Troubleshooting

Common problems and their solutions.

---

## "Geo-blocked" / "BBC iPlayer content unavailable"

BBC iPlayer is only available from UK IP addresses.

1. Open the **System** page and check the geo status indicator.
2. If you are **not using a VPN**: iPlayer requires a UK IP. You will need to route traffic through a UK-based VPN to use iplayer-arr.
3. If you **are using a VPN**: verify the VPN tunnel is actually connected.
   - Check container logs for a successful WireGuard handshake or OpenVPN connection.
   - `docker logs <container>` should show the tunnel coming up without errors.
4. After fixing the VPN connection, return to the **System** page and re-check geo status.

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
4. BBC streams can temporarily fail. Downloads retry automatically, so a brief stall may resolve itself. If it persists, check the logs for repeated errors.

---

## Episode numbering mismatch

BBC episode numbering does not always match TheTVDB. If Sonarr is grabbing the wrong episodes:

1. Open the **Overrides** page in iplayer-arr.
2. Add a series or episode offset to correct the numbering for the affected programme.
3. See [[Episode Overrides]] for a detailed walkthrough.
