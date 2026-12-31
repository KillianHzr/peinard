<p>
<a href="https://github.com/KillianHzr/peinard/releases/latest">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/banner-phone.svg#still">
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/banner.svg#still">
    <source media="(max-width: 600px)" srcset="docs/banner-phone.svg">
    <img src="docs/banner.svg" width="100%" alt="Peinard: low-latency voice chat for people under the same roof. The p lies down on its back, the other letters sit on it, and the whole word rocks.">
  </picture>
</a>
</p>

**You are in the next room, playing the same game, and your voice still goes through a server far away before it reaches the other headset. With Peinard it goes straight from one computer to the other, and never leaves the house.**

**[Download](https://github.com/KillianHzr/peinard/releases/latest)** for Windows and Linux. No account, no cloud.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/call-dark.webp">
    <img src="docs/call-light.webp" width="100%" alt="The app during a call: three people around a circle, their faces ringed in yellow while they talk, and the shared chat on the right">
  </picture>
</p>

*Peinard* is what the French say when nothing is going to bother them for a while.

## What it does

- **Direct audio.** WebRTC from computer to computer on your network, no relay in between.
- **Tuned for delay.** Opus at 96 kb/s in 10 ms frames, with a minimal receive buffer.
- **Clean voices.** Echo cancellation, noise suppression and automatic gain, a sensitivity threshold that cuts
  clicks and breathing, and stronger noise suppression (RNNoise) if you want it.
- **Push to talk** with any key or side mouse button. It works while a game has the focus.
- **Chat and shared notes**, with links, photos, videos and files. Everything stays on the host computer, in a
  folder the host chooses, with a daily copy to another folder if you ask for one.
- **Out of the way.** It lives in the tray, and does no drawing or measuring while hidden.
- **Private.** It only accepts addresses of your own network, and joining takes an access code.
- **Up to date.** It updates itself from GitHub Releases. In English and French.

## Pick a face, or let it pick one for you

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="docs/faces-phone.webp">
    <img src="docs/faces.webp" width="100%" alt="The ten faces of the app: Braise the flame, Caillou the pebble, Bûche the log, Loupiote the firefly, Hou the owl, Chapeau the mushroom, Mousse the moss, Fanal the lantern, Quart the mug and Piquant the hedgehog">
  </picture>
</p>

Ten characters you might meet around a campfire, drawn in code (`src/renderer/src/avatars.ts`).

## Install

Download the latest installer from the [Releases page](https://github.com/KillianHzr/peinard/releases/latest):

- **Windows**: `Peinard-<version>-win-x64.exe`. The app is not code-signed yet, so Windows SmartScreen shows a
  warning: choose *More info → Run anyway*.
- **Linux**: `Peinard-<version>-linux-x86_64.AppImage`. Make it executable, then run it.

On Windows 11 computers where **Smart App Control** is on, Windows blocks unsigned apps, including this
installer and its updates, and offers no per-app exception. A Microsoft Store version, which Windows
trusts, is in preparation.

## Use

1. On the computer that stays on, open Peinard and choose **Host on this computer**. Peinard shows a 6-character
   access code. The first time, your firewall asks whether Peinard may accept connections: allow it on
   private networks.
2. On the other computers, open Peinard, choose **Join someone** and type the code. Peinard finds the host by
   itself; if it does not, type the host's address (for example `192.168.1.16`).

Wired headsets (or 2.4 GHz dongles) keep the delay low; Bluetooth headsets add 150 to 250 ms on their own.
*Settings → Show delay measurements* displays the real figures during a call.

## How it works

```
 host computer                      other computer
┌───────────────────────┐          ┌───────────────────────┐
│ Peinard app           │  signal  │ Peinard app           │
│  ├─ server (ws + udp) │◄────────►│                       │
│  └─ voice engine      │◄════════►│  └─ voice engine      │
└───────────────────────┘  audio   └───────────────────────┘
                          (direct)
```

- `src/server/`: the host's server: UDP discovery, access code, WebRTC signaling, chat and notes over
  WebSocket, media files over HTTP (port 47800, TCP and UDP). It runs inside the app in host mode, or
  standalone with `npm run server`. `store.ts` keeps messages, notes and media as plain files.
- `src/main/`: Electron main process: window, tray, discovery, hosting, backup, push-to-talk key,
  auto-update.
- `src/renderer/`: React interface, the voice engine (`voice.ts`, Opus tuning in `sdp.ts`,
  microphone gate in `public/gate-processor.js`), chat and notes (`space.ts`).
- `src/shared/protocol.ts`: messages exchanged between app and server.

## Develop

Requires Node.js 20 or later.

```sh
npm install
npm run dev          # run the app with hot reload
npm test             # type check, server, chat and notes, microphone gate tests
npm run build && npm run test:voice   # five hidden app instances, fake microphone, muted output
npm run dist         # build an installer into dist/
npm run dist:store   # build the Microsoft Store package (Windows only)
```

Releases are built by GitHub Actions when a `v*` tag is pushed.

## Privacy

Peinard collects nothing; your voice, messages, files and notes never leave your network. See the [privacy policy](PRIVACY.md).

## License

[MIT](LICENSE)
