# Installing Wireshark on Linux

## Kali Linux
Wireshark is preinstalled. Launch it from the menu or run `wireshark`.

## Debian / Ubuntu
```bash
sudo apt update
sudo apt install wireshark
```
When asked "Should non-superusers be able to capture packets?", choose **Yes**.
If you skipped it, run:
```bash
sudo dpkg-reconfigure wireshark-common
```

## Allow your user to capture without sudo
```bash
sudo usermod -aG wireshark $USER
```
Log out and log back in for the change to apply.

## Fedora
```bash
sudo dnf install wireshark
sudo usermod -aG wireshark $USER
```

## Verify
```bash
wireshark --version
tshark -D        # lists capture interfaces
```

## Troubleshooting
- **"You don't have permission to capture on that device":** make sure you are in the `wireshark` group and have logged out and in again.
