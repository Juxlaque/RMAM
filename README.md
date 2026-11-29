# Roblox Multiple Account Manager

<p align="center">
    <img src="Cover/github.png" alt="Logo RMAM">
</p>

<p align="center">
  <a title="Download RMAM" href="https://github.com/Juxlaque/RMAM/releases/download/v1.0.0/RMAM.exe">
    <img alt="Download" src="Cover/download.png" width="275" height="100">
  </a>

  <a title="Discord" href="https://discord.gg/StNWvKABq6">
    <img alt="Discord" src="Cover/discord.png" width="275" height="100">
  </a>
</p>

> [!NOTE]
> This project is still on beta and was made majority with IA!
> Source may available soon!

### **RMAM** — launch and manage several Roblox accounts at once on Windows.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D6?style=flat-square&logo=windows)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet)
![Version](https://img.shields.io/badge/version-1.0.0-95B806?style=flat-square)

> [!WARNING]
> Multi-instance, FastFlags and anti-AFK are unofficial and may break after updates or violate Roblox's Terms of Use. Use accounts you can afford to lose; anti-AFK briefly steals keyboard focus.

> [!CAUTION]
> **Do not share the token of your account!** Anyone with `.ROBLOSECURITY` can log in as you and bypass 2FA. If it leaks: Roblox **Settings → Security → log out of all sessions**, then change your password.

### Features
- Accounts: Roblox login or multi-cookie import, avatars, search, grid/compact views
- Launch: all / selected / one, with delay, place, Job ID and saved places
- Tools: FPS cap, process priority, RAM trim, anti-AFK, rescale / minimise / kill all

### Install
Requires Windows 10/11 and Roblox Player.

1. Download `RMAM.exe` from [Releases](../../releases) (or `release/RMAM.exe`).
2. Run it — portable, no installer; WebView2 is offered if missing.
3. **Add → Roblox Login**, enter a place if you want, then **Launch All**.


> [!TIP]
> **How to find your token**
> Easiest: **Add → Roblox Login**, RMAM captures it automatically.
> Manually: sign in on roblox.com → `F12` → Application/Storage → Cookies → `https://www.roblox.com` → copy the `.ROBLOSECURITY` value → **Add → Cookie Import** (one per line, prefix optional).

### How it works
RMAM captures your `.ROBLOSECURITY` cookie, asks Roblox for an authentication ticket and starts `RobloxPlayerBeta.exe` for each account, while releasing Roblox's singleton handles so the clients can coexist. Everything stays local — the app only contacts Roblox's own APIs.

> [!NOTE]
> **1. Cookies stay on your PC** — encrypted with Windows DPAPI in `%LOCALAPPDATA%\RMAM\data.json`. No server, no telemetry.
> **2. Multi-instance without patching Roblox** — RMAM holds `ROBLOX_singletonMutex` and releases the `ROBLOX_singletonEvent` handles of running clients.
