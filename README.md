# BeamCut

Preview your live Premiere Pro timeline on your phone and send notes back as timeline markers.

![BeamCut’s Premiere Pro panel beside a live phone preview](media/cover.png)

[Buy BeamCut on Payhip](https://payhip.com/b/BP51i) · by GowthamGFX & RedCut

BeamCut helps editors check vertical video on the screen where people will watch it. Scan a QR code in Premiere Pro to see how captions, framing and pacing look on a phone while you edit. The preview runs in the phone’s browser over the local network, so you can skip the export and file transfer.

## Key features

- **Check caption placement.** Reels and safe-zone overlays show where interface elements could cover text. A grid helps check alignment.
- **Review individual frames.** Play, pause and step through the timeline from your phone.
- **Leave notes in context.** Send a note from the phone and BeamCut adds it as a marker on the Premiere Pro timeline.
- **Adjust the preview.** Fit, fill, rotate or go full screen, with video up to 1,920 pixels on the long edge.
- **Manage access.** Pair multiple phones and generate a new QR code to disconnect them all.

| Pairing in Premiere Pro | Checking Reels safe zones | Platforms and controls |
| --- | --- | --- |
| ![Three steps from opening the panel to playback](media/beamcut-03.png) | ![The same edit with and without the safe-zone overlay](media/beamcut-04.png) | ![Desktop support, network options and phone controls](media/beamcut-05.png) |

## How it works

BeamCut takes video directly from Premiere Pro through Mercury Transmit. The phone sees the sequence output without the surrounding desktop or editing interface.

1. **Capture and encode.** The C++ plugin in `plugin/src/BeamCutTransmit.cpp` copies each frame. A worker in `plugin/src/FrameSender.*` scales it, uses the platform JPEG encoder and sends it over local TCP to the panel.
2. **Relay the preview.** A Node.js process inside the Adobe CEP panel runs `panel/server/relay.js`. It serves the phone web app over HTTP and streams JPEG frames over WebSocket. If a phone falls behind, the relay sends the newest frame and skips stale ones.
3. **Send controls back.** The web app in `panel/mobile/` sends playback commands and notes to the relay. The panel bridge in `panel/js/panel.js` invokes ExtendScript in `jsx/host.jsx` to apply them in Premiere Pro.

The relay runs only while the panel is open. Video stays on the local network. The panel puts the pairing QR code front and center, while the phone uses small translucent controls to keep the picture visible.

**Licensing and installation.** The panel checks paid licenses offline using Ed25519 in `panel/server/license.js`. The scripts in `installer/` handle installation of the native plugin and CEP panel on macOS and Windows.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Video output | C++, Adobe Premiere Pro SDK, Mercury Transmit, macOS ImageIO, Windows Imaging Component |
| Panel and host integration | Adobe CEP, JavaScript, Node.js, ExtendScript |
| Local streaming | TCP, HTTP, WebSocket, JPEG |
| Phone web app | Safari on iOS, Chrome on Android |

## Run BeamCut locally

1. Install the macOS or Windows package from your purchase.
2. In Premiere Pro, open **Settings/Preferences → Playback → Video Device** and enable **BeamCut**.
3. Open **Window → Extensions → BeamCut**, activate your license and keep the panel open.
4. Connect your phone and computer to the same Wi-Fi network. Scan the panel’s QR code and press play in Premiere Pro.

If the router blocks communication between devices, open **Can't connect?** in the panel for help using the computer’s hotspot.

## About this repository

BeamCut 2 is a paid Premiere Pro plugin available for macOS and Windows. Its source code is private because it is a commercial product. This public showcase documents the interface design and architecture. The paths above refer to the private source tree. This repository contains no buildable plugin or installers.
