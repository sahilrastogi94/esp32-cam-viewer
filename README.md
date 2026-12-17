# K10 Camera – HTTPS viewer

Browser viewer for the UNIHIKER K10 camera web server firmware, for trying
Chrome's Local Network Access from an HTTPS page.

Open the GitHub Pages URL, enter the IP address shown on the K10's screen (or add
`?host=192.168.x.x` to the URL) and press Connect. Chrome asks once for permission
to access devices on your local network.

**Transport** picks how video arrives:

- **WebSocket**: JPEG frames over `ws://<board-ip>/ws`.
- **MJPEG**: `<img src="http://<board-ip>/stream">`. The WebSocket stays open for
  status and controls (sending `frames=0`), so this uses two of the board's
  stream slots. If the console reports the image request was "automatically
  upgraded to HTTPS", Chrome isn't exempting `<img>` from mixed content.

`&transport=mjpeg` in the URL selects MJPEG. Use the IP address, not a hostname:
Chrome lets HTTPS pages use plain `ws://`/`http://` only for private IP addresses
and `.local` names. MJPEG mode needs firmware that supports the `frames` command.
