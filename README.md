# ScreenLink

Share screens between one Windows PC and one Android phone over your own Wi-Fi.
No accounts, no internet, no install.

![The ScreenLink page in Chrome](screenlink-page.png)

- **PC to phone:** the PC's screen and the PC's sound.
- **Phone to PC:** the phone's screen only (Android 7 cannot capture what the
  phone plays; that API arrived in Android 10).

Both directions can run at the same time.

## How to use it

On the PC: unzip `SCREENLINK-v1.0-win64.zip`, run `ScreenLink.exe`, allow it
through Windows Firewall (Private networks), and the page opens in Chrome.
Press **Share this PC**, pick **Entire screen**, and tick **Share system audio**
if you want the sound.

On the phone: install `ScreenLink-v1.0-android.apk`, open it, press **Find PC**
(or type the address the PC window shows), press **Connect**, then
**Share my screen** and allow the capture.

## How it works

- `ScreenLink.exe` is one self-contained Windows program: it serves the page on
  `127.0.0.1:8080`, listens for the phone on TCP 9090, and answers the phone's
  "Find PC" broadcast on UDP 9091.
- The page captures this PC with Chrome's `getDisplayMedia` (screen + system
  audio), encodes frames as JPEG and audio as 16 kHz mono PCM, and sends them
  to the program over a WebSocket.
- The Android app captures the phone with `MediaProjection` and sends JPEG
  frames over the same TCP connection.
- Wire format, both directions: `[type:1][length:4 big endian][payload]`,
  type 1 = JPEG, type 2 = PCM.

Nothing leaves the local network.

## Limits

- Windows 10/11 64-bit and an Android phone with Chrome on the same Wi-Fi.
- One phone and one PC at a time.
- Not tested on a real Windows PC yet; the Android app is untested on a real
  device too.
- No audio from the phone, and no remote control: this shares screens, it does
  not drive the other device.

## Build

- PC: Go 1.21+, `cd pc && go build` (the page is embedded with `go:embed`).
- Android: `./build_apk.sh`, which uses the plain SDK tools (`aapt2`, `d8`,
  `apksigner`) with no Gradle. Compiles against `android.jar` API 24 to keep it
  honest about Android 7.
