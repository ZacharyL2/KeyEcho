<p align="center">
  <img src="./docs/assets/keyecho-hero.png" alt="KeyEcho — fast-responsive keyboard sounds with every keystroke. Open-source keyboard sound utility built with Tauri and Rust." />
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/14140" target="_blank"><img src="https://trendshift.io/api/badge/repositories/14140" alt="ZacharyL2/KeyEcho | Trendshift" width="250" height="55" /></a>
</p>

# KeyEcho

KeyEcho is a tiny open-source desktop app that plays pleasant keyboard sounds
while you type. It is built with Tauri, Rust, and Solid, and is designed to stay
local, fast, and easy to audit.

[Website](https://keyecho.app) · [Download](https://github.com/ZacharyL2/KeyEcho/releases/latest) · [Custom sounds](docs/guides/custom-sounds.md)

## Why

- Local keyboard event handling for low-latency sound playback.
- Cross-platform builds for Windows, macOS, and Linux.
- Small native desktop footprint instead of a bundled browser runtime.
- No account, cloud sync, or typing-content analytics.
- Custom sound packs for people who want to tune the typing feel.

## Sound Packs

KeyEcho itself stays free and open source. Optional Crafted Packs are one-time
purchases. They are not a subscription, and they are not required to use the
app.

Crafted Packs are $3.99 each. All Sounds Forever is $9.99 once and includes
every current and future official Crafted Pack. Browse and try them at
[keyecho.app/packs](https://keyecho.app/packs). Free packs download into the
app; paid packs unlock with a license key.

Want to create your own? See the [custom sounds guide](docs/guides/custom-sounds.md)
for recording, processing, and adding your own sound packs to KeyEcho.

## Documentation

- [Custom sounds guide](docs/guides/custom-sounds.md)
- [Performance notes](docs/reference/performance.md)
- [Changelog](CHANGELOG.md)

## Install

### Package managers

macOS (Homebrew):

```bash
brew install --cask keyecho
```

Windows (winget):

```powershell
winget install ZacharyL2.KeyEcho
```

Windows (Microsoft Store): [KeyEcho on Microsoft Store](https://apps.microsoft.com/detail/xp89c8d1ljsjrj)

### Direct downloads

Download the latest installer from the
[GitHub Releases page](https://github.com/ZacharyL2/KeyEcho/releases/latest).

Supported targets:

- Windows x64 / ARM64
- macOS Intel / Apple Silicon
- Linux x64 / ARM64

KeyEcho needs the operating system permissions required for global keyboard
event listening. It maps key events to local sound playback; it does not upload
typed content.

## How KeyEcho compares

| App         | Platforms             | Engine                     | Open source    | Pricing                                       | Custom sound packs |
| ----------- | --------------------- | -------------------------- | -------------- | --------------------------------------------- | ------------------ |
| **KeyEcho** | macOS, Windows, Linux | Rust + Tauri (no Electron) | Yes (AGPL-3.0) | Free core; optional packs $3.99 or $9.99 once | Yes                |
| Mechvibes   | Windows, macOS, Linux | Electron                   | Yes (MIT)      | Free                                          | Yes                |
| Klack       | macOS only            | Native Swift               | No             | Paid one-time                                 | No                 |

## FAQ

**Does KeyEcho use Electron?**
No. KeyEcho runs a native Rust audio engine inside Tauri. Selected sound packs
are predecoded into shared memory buffers (`<= 10 MiB`) so key presses play
without decoding audio on the hot path. See
[Performance notes](docs/reference/performance.md).

**Is KeyEcho free?**
Yes. The app and its bundled sound packs are free and open source under
AGPL-3.0. Optional Crafted Packs are $3.99 each, or $9.99 once for All Sounds
Forever, with no subscription.

**Does KeyEcho log or upload what I type?**
No. Keyboard events stay local to trigger audio playback. KeyEcho does not
require an account and does not send typed text anywhere.

**Can I use my own keyboard recordings?**
Yes. You can import custom sound packs from WAV/OGG recordings by following the
[custom sounds guide](docs/guides/custom-sounds.md).

## Development

### Prerequisites

- [Rust and Cargo](https://www.rust-lang.org/tools/install)
- [pnpm](https://pnpm.io/installation)

### Run Locally

```bash
git clone git@github.com:ZacharyL2/KeyEcho.git
cd KeyEcho
pnpm install
pnpm dev
```

### Useful Commands

```bash
pnpm web:dev       # Vite frontend only
pnpm web:build     # Type-check and build the frontend
pnpm test:rust     # Rust tests
pnpm test          # Rust tests, web tests, and frontend build
pnpm build         # Tauri production build
```

## License

KeyEcho is released under the [AGPL-3.0 license](./LICENSE).

The interface icons come from [Hugeicons Free](https://hugeicons.com) under the
MIT license; its notice is in [src/icons.LICENSE.md](./src/icons.LICENSE.md).
