# QR to Christmas Tree Animation

A 16-second vertical (9:16) animation. A glowing QR code bursts into particles that form a spinning Christmas tree. Made with HTML, CSS and JavaScript only, with no libraries.

## How to run

1. Download `qr-christmas-tree.html`.
2. Open it in a web browser (Chrome on a computer is best).

No install or internet connection is needed.

## Controls

- **Replay:** starts again from the QR code.
- **Record video:** records one 16-second loop and downloads it as MP4 or WebM, depending on the browser. Keep the tab open while recording.
- **Tap or click the animation:** hides or shows the buttons.

## Timeline

| Time | What happens |
|---|---|
| 0–1.5s | QR code and falling 0s and 1s |
| 1.5–2.4s | QR code bursts apart |
| 2.2–4.5s | Particles form the tree |
| 4.2s onward | Star and colored lights appear |
| 5.5s onward | Colors change: emerald, silver and red, blue and gold, cyan |

## How to change it

Edit these values inside the `<script>` tag:

| Value | Controls |
|---|---|
| `LOOP` | Length of one loop, in seconds |
| `COUNT` | Number of particles (lower it for slow phones) |
| `PALETTES` | Tree colors |
| `BULBS` | Light colors |
| `.65` in `const spin` | Spin speed |

## Limits

- The QR code is decoration only. **It will not scan.**
- Smoothness depends on your device.
- The 3D look is simulated on a flat 2D canvas.
