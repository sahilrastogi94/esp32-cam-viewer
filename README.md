# K10 Camera – HTTPS viewer

Browser viewer for the UNIHIKER K10 camera web server firmware. It connects to the
board over `ws://<board-ip>/ws`, to try Chrome's Local Network Access from an
HTTPS page.

Open the GitHub Pages URL, enter the IP address shown on the K10's screen (or add
`?host=192.168.x.x` to the URL) and press Connect. Chrome asks once for permission
to access devices on your local network.

Use the IP address, not a hostname: Chrome lets HTTPS pages use plain `ws://` only
for private IP addresses and `.local` names.
