# VPN Pulse Windows — Beta test builds

This directory contains **test-only** release candidates for VPN Pulse Windows.

- Source repository: private `darrtah/vpn-pulse-windows`.
- Source revision: `7726b790b573e5e41c72b66a9a9e40678471b680`.
- Package: `VPN-Pulse-Windows-v2.4-rc1-portable.zip`.
- Package SHA-256: `9ff984a8957bb7823a3a20ca28cee28580336b829831a8de5933a6ceaf2a5b1d`.
- Embedded EXE SHA-256: `e59a5f9aff778ffe764c4a1636255d8946a6083660704ec5f494483106ab8dd7`.
- Built with Go 1.23.2 Linux amd64 cross-compilation to Windows amd64. Code unit tests passed.
- Separate Windows self-hosted CI for the source revision succeeded. Its Windows-native EXE checksum is different from this cross-compiled candidate.
- This is not a production-approved release. Windows GUI, live Happ VPN profiles, upgrade and rollback have not been tested end-to-end.
- The package does not contain `xray.exe`. Use a trusted local copy beside the EXE.
- Exit your installed app and back it up before trying this beta. User settings reside outside the program directory.

## Isolation

The Network Monitor release feed `/updates/stable.txt` and binaries `/stable/NetworkMonitor-*` are not modified by VPN Pulse.

There is intentionally **no stable feed** for VPN Pulse yet. Do not turn this beta ZIP into a stable automatic update until the source, ZIP and on-device upgrade have been verified.
