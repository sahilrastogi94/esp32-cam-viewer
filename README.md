# ESP32 Camera – HTTPS viewer

Browser viewer for the ESP32 camera web server firmware, for trying
Chrome's Local Network Access from an HTTPS page. Works with the UNIHIKER K10
(GC2145, software JPEG) and the FireBeetle 2 ESP32-S3 (OV2640, OV3660 or OV5640 with
hardware JPEG, or OV7670 with software JPEG):
it shows only the controls the connected board reports.

Open the GitHub Pages URL and press **Find boards**. Chrome asks once for permission
to access devices on your local network. If one board answers, the page connects to
it; if several do, pick one. On later visits it searches by itself.

You can also enter the IP address shown on the ESP32's screen (or add
`?host=192.168.x.x` to the URL) and press Connect.

A web page can't search a network, so the viewer tries these addresses:

- the firmware's default names, `firebeetle-cam.local` and `k10-cam.local`, and the
  same names ending in `-2`, which a second board of the same type uses
- names of boards it has connected to before
- the last address used

A board with its own name has to be connected to once, by IP or by `name.local`.
If nothing is found, check that the board and the browser are on the same network.
Guest networks, VPNs and some office routers block these names; the IP address may
still work.

**Transport** picks how video arrives:

- **WebSocket**: JPEG frames over `ws://<board-ip>/ws`.
- **MJPEG**: `<img src="http://<board-ip>/stream">`. The WebSocket stays open for
  status and controls (sending `frames=0`), so this uses two of the board's
  stream slots. If the console reports the image request was "automatically
  upgraded to HTTPS", Chrome isn't exempting `<img>` from mixed content.

`&transport=mjpeg` in the URL selects MJPEG. Use the IP address or the `.local` name:
Chrome lets HTTPS pages use plain `ws://`/`http://` only for private IP addresses
and `.local` names. MJPEG mode needs firmware that supports the `frames` command.
