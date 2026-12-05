# Installing Wireshark on macOS

## Option 1: Official installer
1. Go to https://www.wireshark.org/download.html
2. Download the **macOS** disk image (Intel or Apple Silicon, match your Mac).
3. Open the `.dmg` and drag Wireshark into Applications.
4. Run the **Install ChmodBPF** package included in the disk image. This lets Wireshark capture without root.
5. Restart your Mac or log out and in.

## Option 2: Homebrew
```bash
brew install --cask wireshark
```

## Verify
Open Wireshark and select `en0` (usually Wi-Fi) to start a capture.

## Troubleshooting
- **No capture permission:** reinstall ChmodBPF and restart.
