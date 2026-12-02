# VPN Pulse Windows — Beta builds

This folder hosts **VPN Pulse Windows** test candidates only. Source code is private in `darrtah/vpn-pulse-windows`.

## Beta 2.4 — 2026-12-02

- Package: `VPN-Pulse-Windows-v2.4-portable.zip`
- Package SHA-256: `9ff984a8957bb7823a3a20ca28cee28580336b829831a8de5933a6ceaf2a5b1d`
- Included EXE SHA-256: `e59a5f9aff778ffe764c4a1636255d8946a6083660704ec5f494483106ab8dd7`
- Windows x64 self-hosted CI: success, [run 46852398128](https://github.com/darrtah/vpn-pulse-windows/actions/runs/46852398128).
- Local Go tests, Windows vet and Windows cross-build passed.
- Real Windows GUI, VPN connectivity, and in-app update/restart are not yet user-verified.
- Run the app with your existing trusted `xray.exe` beside the EXE. The ZIP does **not** contain Xray.
- The release is **unsigned**. Do not treat it as a stable release.
- The Windows Pulse updater's stable feed is deliberately not published until a stable candidate is approved.

This subtree is independent from Network Monitor's `stable/` packages and `updates/stable.txt`. Do not modify those assets for VPN Pulse.
