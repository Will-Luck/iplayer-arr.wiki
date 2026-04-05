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
