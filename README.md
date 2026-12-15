# ScreenLink

Share screens between one Windows PC and one Android phone over your own Wi-Fi.
No account, no internet, no install.

![The ScreenLink page in Chrome](screenlink-page.png)

- **PC to phone:** the PC's screen and the PC's sound.
- **Phone to PC:** the phone's screen only (Android 7 cannot capture what the
  phone plays; that API arrived in Android 10).

Both directions can run at the same time. Nothing leaves the local network.

## How to use it

On the PC: unzip `SCREENLINK-v1.1-win64.zip`, run `ScreenLink.exe`, allow it
through Windows Firewall (or run `Allow-in-Windows-Firewall.bat` as
administrator), and the page opens in Chrome. Press **Share this PC**, pick
**Entire screen**, and tick **Share system audio** if you want the sound.

On the phone: install `ScreenLink-v1.1-android.apk`, open it, then either
press **Find PC**, point the phone camera at the QR code on the PC page, or
type one of the addresses the PC window lists. Press **Connect**, then
**Share my screen** and allow the capture.

If it will not connect, press **Test** in the app: it says whether the PC
refused, timed out (usually the firewall), or gave an address that is not on
your Wi-Fi.

## Frame rate

Both sides send as fast as they can, then settle where the slower end can keep
up. Nothing is capped at 8 fps any more.

- On the page, **Frames** is the target (10-30 fps) and **Detail** the starting
  picture size. When encoding or the link cannot keep up, the page lowers
  quality first and width second, and climbs back when there is headroom. Each
  panel shows live numbers: fps, encode time, width, kbit/s.
- On the phone, **Send** picks the capture size (Auto, Fast 360p, Normal 480p,
  High 540p) and **Frames** the target (10/15/20/24/Max). In Auto it trims JPEG
  quality to hold the rate, and it reports its measured fps and ms/frame back
  to the PC page.

Where the limit usually is:

| Direction | Bottleneck | What helps |
| --- | --- | --- |
| Phone to PC | the phone's JPEG encoder (roughly 40-60 ms per 480x852 frame on a Cortex-A7) | Fast 360p, quality Auto |
| PC to phone | the phone's JPEG decode, and the PC's encode on old CPUs | Detail Normal or Fast, 20-24 fps |
| Both | Wi-Fi, only at high settings | lower Detail |

The phone's numbers above are estimates from the hardware class, not
measurements on the device; the app prints its real measured fps and ms/frame
on screen and on the PC page.

## When the phone cannot reach the PC

The PC lists every address it has, with its adapter name, and the page shows a
QR code for each one.

1. **Firewall.** Allow `ScreenLink.exe` on Private networks, or run
   `Allow-in-Windows-Firewall.bat` (adds inbound rules for TCP 9090 and UDP
   9091 on every profile).
2. **Several addresses.** VPN and virtual adapters (Cloudflare WARP,
   VirtualBox, Hyper-V, WSL) are never reachable from the phone. The PC marks
   them in the page; use the plain Wi-Fi/Ethernet address.
3. **VPN / WARP on the PC.** Turn it off while using ScreenLink.
4. **Not the same network.** The phone must be on Wi-Fi (not mobile data), on
   the same router, not a guest network, and the router must not isolate
   clients.

## How it works

- `ScreenLink.exe` is one self-contained Windows program: it serves the page on
  `127.0.0.1:8080`, listens for the phone on TCP 9090, and answers the phone's
  "Find PC" broadcast on UDP 9091 with every address it has.
- The page captures this PC with Chrome's `getDisplayMedia` (screen + system
  audio), encodes frames as JPEG and audio as 16 kHz mono PCM, and sends them
  to the program over a WebSocket.
- The Android app captures the phone with `MediaProjection` and sends JPEG
  frames over the same TCP connection. It reads the PC's video and plays the
  PC's sound.
- The QR code on the page is a `screenlink://connect?host=...&port=...` link;
  the app opens pre-filled and connects.
- The app sends a small JSON status frame (type 3) every 2 s with its measured
  frame rate, frame cost and capture size; the page shows it.
- Wire format, both directions: `[type:1][length:4 big endian][payload]`,
  type 1 = JPEG, type 2 = PCM.

## Limits

- Windows 10/11 64-bit and an Android phone on the same Wi-Fi.
- One phone and one PC at a time.
- Not tested on a real Windows PC or a real Android phone by us. Both sides
  show their own measured frame rate so the limit is visible, not guessed.
- No audio from the phone, and no remote control: this shares screens, it does
  not drive the other device.

## Build

- PC: Go 1.21+, `cd pc && go build` (the page is embedded with `go:embed`).
- Android: `./build_apk.sh`, which uses the plain SDK tools (`aapt2`, `d8`,
  `apksigner`) with no Gradle. The sources are compiled against the API 24
  `android.jar` as a check, so nothing newer than Android 7.0 is referenced.
