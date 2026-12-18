<p align="center">
  <img src="docs/banner.svg" alt="Orbit — your AI profiles, notes and Roblox projects in one desktop app" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Nikstro/orbit-releases/releases/latest/download/Orbit-Windows.zip">
    <img src="https://img.shields.io/badge/Download_for_Windows-2670EB?style=for-the-badge&logo=windows11&logoColor=white" alt="Download Orbit for Windows" height="48">
  </a>
</p>

<p align="center">
  <a href="https://github.com/Nikstro/orbit-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Nikstro/orbit-releases?label=latest&color=2670eb" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2011%20%7C%2010%20(64--bit)-informational" alt="Platform">
  <img src="https://img.shields.io/badge/updates-signed%20%26%20automatic-success" alt="Signed automatic updates">
  <a href="https://github.com/Nikstro/orbit-releases/releases"><img src="https://img.shields.io/github/downloads/Nikstro/orbit-releases/total?color=555" alt="Downloads"></a>
</p>

---

**Orbit** is a local-first desktop workspace for people who build with AI. Keep separate
ChatGPT, Claude and Gemini profiles side by side, organise your project notes in a
linked graph, and keep your Roblox places, playtests and scripts in one place.
Everything stays on your PC.

<p align="center">
  <img src="docs/screenshots/overview.png" alt="Project overview with tasks and activity" width="88%">
</p>

## ✨ Highlights

| | |
|---|---|
| 🧑‍🚀 **Profiles** | One profile per AI account, each opening its own desktop window and sign-in. Run several accounts at once. |
| 🗂️ **Projects in three steps** | Name it, pick where the files come from, then choose optional connections. You can always go back a step. |
| 🕸️ **Note graph** | See how your notes link together. Nodes never overlap, and **Graph distance** in the graph settings controls the spacing. |
| 🪐 **Orbit mode** | Turn your graph into a solar system: folders circle the centre like planets, with their files as moons. |
| 🛡️ **Safe sync** | Files synced from other PCs are checked one by one. Disguised programs and risky files are held for review before they reach your project. |
| 🌍 **5 languages** | English, Deutsch, Español, Русский and Português. |
| ✍️ **Rich writing** | Bold, italic, underline, fonts, sizes, headings, lists, tables, images with drag handles, and a built-in drawing pad. |
| 🎮 **Roblox places** | Link experiences and subplaces by ID or URL, give them your own names and icons, and open them in Studio in one click. |
| 🏷️ **Tags & collections** | Coloured tags you can create, edit and delete. Filter every file by tag, multi-select and bulk-remove. |
| 📥 **Project inbox** | Quick notes in nested folders, AI handoff briefs, and an import queue where you can review large files before accepting them. |
| 🔄 **Signed updates** | Orbit checks this repository for new releases and installs only updates signed with the Orbit release key. |

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/profiles.png" alt="Profiles"><p align="center"><b>Profiles</b>: one card per AI account</p></td>
    <td width="50%"><img src="docs/screenshots/new-project.png" alt="New project wizard"><p align="center"><b>New project</b>: a short three-step wizard</p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/graph.png" alt="Graph"><p align="center"><b>Graph</b>: linked notes, no overlaps</p></td>
    <td width="50%"><img src="docs/screenshots/roblox.png" alt="Roblox places"><p align="center"><b>Experiences</b>: Roblox places with custom names</p></td>
  </tr>
</table>

## 🚀 Install

1. **[Download Orbit-Windows.zip](https://github.com/Nikstro/orbit-releases/releases/latest/download/Orbit-Windows.zip)**
2. Right-click the zip → **Extract All…** into a folder of your choice, for example `Documents\Orbit`.
3. Open the folder and double-click **`Orbit.exe`**.
4. If Windows SmartScreen says *"Windows protected your PC"*, click **More info → Run anyway**.
   Orbit isn't code-signed with a paid certificate yet, but every update it downloads is signature-checked.
5. Enter your name, pick your first AI profile, and you're set.

**Works on:** Windows 11 and Windows 10, 64-bit (also Windows 11 on ARM through Windows' built-in x64 emulation).
Nothing else to install on Windows 11. On Windows 10, Orbit needs the free Microsoft Edge WebView2 Runtime.
Most PCs already have it, and if yours doesn't, Orbit tells you and opens the [download page](https://developer.microsoft.com/microsoft-edge/webview2/).

## 🔄 Updates

You only download Orbit once. It checks for a new release on startup and every six hours,
then installs verified updates automatically while you're on the Profiles screen.
To control this, open **Settings → Updates**, where you can also press **Check now** or switch to *Local only*.

Updates only replace program files. Your projects, notes, profiles and sign-ins are never
touched, and the previous build is kept in `app\previous-builds`.

## 🔒 Privacy

- Your projects and notes are stored locally on your PC.
- Orbit doesn't send your documents or prompts to any AI provider. Profiles simply open each provider's own app or site.
- Roblox lookups use public Roblox information only. Nothing is published to Roblox.
- This repository contains **only release files**. It holds no source workspace, projects, accounts or keys.

## ❓ FAQ

<details>
<summary><b>Where is my data stored?</b></summary>

In `%LOCALAPPDATA%\OrbitDesk`. Deleting the Orbit program folder doesn't delete your data.
</details>

<details>
<summary><b>How do I change the language?</b></summary>

Open **Settings → Language**, click the language box and pick one from the list. The language applies to the whole app.
</details>

<details>
<summary><b>How do I uninstall?</b></summary>

Delete the Orbit folder. To also remove your data, delete `%LOCALAPPDATA%\OrbitDesk`.
</details>

<details>
<summary><b>Something's broken. Where do I report it?</b></summary>

[Open an issue](https://github.com/Nikstro/orbit-releases/issues/new) with a short description and a screenshot.
</details>
