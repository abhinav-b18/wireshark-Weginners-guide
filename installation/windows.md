Installing Wireshark on Windows
Go to https://www.wireshark.org/download.html
Download the Windows x64 Installer.
Run the installer and click Next through the license screen.
Keep the default components selected (Wireshark, TShark, plugins).
When asked about Npcap, allow it to install. Npcap is the capture driver Wireshark needs on Windows.
Finish the installation and launch Wireshark.
Verify
Open Wireshark. You should see a list of interfaces with activity graphs.
Double-click your active interface (Wi-Fi or Ethernet) to start a capture.
Troubleshooting
No interfaces listed: reinstall Npcap from the Wireshark installer, then restart.
Capture fails on Wi-Fi: try running Wireshark as Administrator.
