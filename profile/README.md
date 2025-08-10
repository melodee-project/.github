<div align="center">

# <img src="https://github.com/melodee-project/melodee/blob/0ae0d27c897138a86d6e1a6f3940e14ebf657414/graphics/melodee_logo.png" alt="Melodee Logo" style="width:48px; height:auto;" /><span style="padding-bottom:10px;"> Melodee Music System </span>

**Self‑hosted music streaming, built for *huge* libraries.**

<sub>Server • Android Auto • Desktop</sub>

---

</div>

## ✨ What’s inside

| App | What it is | Highlights |
|---|---|---|
| **Melodee (server)** | Industrial‑grade music server with web UI and APIs | .NET 9 + Blazor UI · OpenSubsonic‑compatible API · Docker/Podman deploy · PostgreSQL · Job engine (scheduled scans) · Inbound → Staging → Production pipeline |
| **Melodee Player (Android Auto)** | Native Android app for in‑car and phone playback | Jetpack Compose UI · Android Auto (Media3) with voice commands · Playlist & search · Persistent now‑playing |
| **MeloAmp (desktop)** | Cross‑platform Electron desktop client | React + Material UI · Theming · Queue & playlists · Equalizer · Cross‑platform packaging |

> Repos: [melodee](https://github.com/melodee-project/melodee) · [melodee-player](https://github.com/melodee-project/melodee-player) · [meloamp](https://github.com/melodee-project/meloamp)

---

## 🚀 Quick start

> **Goal:** get the server running, then connect a client.

1) **Run the Melodee server**  
Use Docker/Podman with the provided compose file. See the server’s **Quick Start** for env vars and commands:
- 👉 **Server setup:** https://github.com/melodee-project/melodee#quick-start

2) **Pick a client**  
- **Android (with Android Auto):** Install and point the app at your server URL → https://github.com/melodee-project/melodee-player
- **Desktop (Linux/Windows/macOS):** Build/run the Electron app → https://github.com/melodee-project/meloamp

3) **Open the Web UI**  
Once the container is up, visit the web interface (default port from your compose `.env`). Create the first user (auto‑admin) and start scanning your library.

---

## 🧩 Features at a glance

<details>
<summary>Server · Melodee</summary>

- **Web UI** built with Blazor (Radzen components)
- **APIs:** OpenSubsonic‑compatible + native REST API
- **Media pipeline:** inbound → staging (manual edits) → production
- **Jobs engine:** cron‑like scheduled scans/updates
- **Containers:** first‑class Docker/Podman; PostgreSQL included
</details>

<details>
<summary>Android · Melodee Player</summary>

- **Android Auto** optimized UI with **Media3** & voice commands
- Jetpack **Compose** + Material Design 3
- Search, playlists, persistent now‑playing bar
</details>

<details>
<summary>Desktop · MeloAmp</summary>

- **Electron + React** client with Material UI
- Queue management, favorites, theming, **equalizer**
- Cross‑platform builds (AppImage, DEB, RPM, Snap, etc.)
</details>

---

## 🧰 For developers

- **Server repo:** https://github.com/melodee-project/melodee
- **Run locally:** `dotnet run --project src/Melodee.Blazor` (see repo for details)
- **Contributing:** check the server’s **Contributing Guide** and open issues/PRs

---

## 🔗 Helpful links

- **Website:** https://www.melodee.org
- **Server docs & Discussion:** see the [melodee repo](https://github.com/melodee-project/melodee)
- **Issues:** open issues in the relevant repo

---

## ⚖️ Licensing

Everything in the Melodee Github Organization is released under the MIT License. See the `LICENSE` file in each repo.

---

<div align="center">

Made with ❤️ by the Melodee community

</div>

