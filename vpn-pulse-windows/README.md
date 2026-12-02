# VPN Pulse Windows — update distribution

This directory contains releases for a separate Windows application, VPN Pulse.

- `beta/` — unsigned test builds. Manual install only.
- `stable/` — future reviewed releases; **no live stable feed until Windows validation**.

The client checks `stable/latest.txt` only. If that path returns 404, no stable update is available.

The source repository is private: `darrtah/vpn-pulse-windows`.

**Isolation:** Do not change Network Monitor's `stable/`, `updates/stable.txt`, or any of its executable files.
