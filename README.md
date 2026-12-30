# Geng-zy Homebrew Tap

Official [Homebrew](https://brew.sh) tap for [**Kith-server**](https://github.com/Geng-zy/Kith-server) — a standalone native Apple Silicon macOS AI companion with local MLX voice, four-layer timeline memory, and headless local UDS daemon isolation.

## Requirements

- Apple Silicon Mac (`arm64`)
- macOS 15 (Sequoia) or later

## Installation

```bash
brew tap Geng-zy/tap
brew install --cask kith
```

## Upgrading

```bash
brew upgrade --cask kith
```

## First Launch (Unsigned Open-Source Build)

Open-source releases ship with Hardened Runtime enabled and without paid Apple Developer notarization. On first launch, use any of the following:

1. Right-click `/Applications/Kith.app` in Finder → choose **Open** → confirm **Open**.
2. Open **System Settings → Privacy & Security** and click **Open Anyway**.
3. Or clear the quarantine attribute in Terminal:
   ```bash
   xattr -dr com.apple.quarantine /Applications/Kith.app
   ```

## License

Cask metadata in this tap is licensed under `MIT + No Capture License (MITNC-1.1)`. See [Geng-zy/Kith-server](https://github.com/Geng-zy/Kith-server).
