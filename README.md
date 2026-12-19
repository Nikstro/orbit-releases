<p align="center">
  <img src="docs/banner.svg" alt="Orbit: every AI account you use, side by side" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Nikstro/orbit-releases/releases/latest/download/OrbitSetup.exe"><img src="docs/download.svg" alt="Download Orbit for Windows" width="460"></a>
</p>

<p align="center">
  <a href="https://github.com/Nikstro/orbit-releases/releases/latest/download/Orbit-Windows.zip">Portable zip</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Nikstro/orbit-releases/releases">Release notes</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Nikstro/orbit-releases/issues/new">Report a problem</a>
</p>

<p align="center">
  <a href="https://github.com/Nikstro/orbit-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Nikstro/orbit-releases?label=release&color=2670eb&style=flat-square" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-11%20%7C%2010-2670eb?style=flat-square" alt="Windows 11 and 10">
  <img src="https://img.shields.io/badge/updates-signed-2670eb?style=flat-square" alt="Signed updates">
</p>

<br>

Orbit lets you keep several AI accounts on one PC and use them at the same time.
Each account becomes a **profile**. A profile opens the real ChatGPT, Claude or Gemini
desktop app in its own window, with its own sign-in, so a work account, a personal account
and a client account can all be open side by side. No switching, no signing out.

Orbit is also built for teams. Share a project with your teammates and choose what they get:
just the files, or the files **and the AI**. Shared with the AI, everyone works with the same
AI profile and the same project context, like one shared brain, and Orbit shows how much of
the account each person used.

<p align="center">
  <img src="docs/screenshots/accounts.png" alt="Four AI profiles with their plans, limits and costs" width="92%">
</p>

## What it does

<table>
  <tr>
    <td width="56" valign="top"><img src="docs/icons/accounts.svg" width="48" alt=""></td>
    <td valign="top">
      <b>Several accounts of the same AI</b><br>
      Two Claude accounts, three ChatGPT accounts, any mix. Each profile has its own app
      data, so chats, sessions and settings never mix. One profile per app can use your
      normal install if you want to keep its existing history.
    </td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/icons/share.svg" width="48" alt=""></td>
    <td valign="top">
      <b>One project, one AI, the whole team</b><br>
      Share a project with files only, or with the AI profiles you use for it. Teammates
      get the same profile with one click, and share codes let you hand a single profile to
      someone without a project.
    </td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/icons/usage.svg" width="48" alt=""></td>
    <td valign="top">
      <b>Limits and costs at a glance</b><br>
      See each account's 5-hour and weekly usage, when it resets, what the plan costs and
      when it renews. Orbit reads the limits from the Claude desktop app and from Codex by itself;
      for other accounts you can type them in.
    </td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/icons/team.svg" width="48" alt=""></td>
    <td valign="top">
      <b>Shared accounts, fair usage</b><br>
      When a team shares one AI account, Orbit shows how much of the weekly limit each
      person used. Usage that can't be traced to anyone is shown as unknown rather than guessed.
    </td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/icons/projects.svg" width="48" alt=""></td>
    <td valign="top">
      <b>Projects and notes</b> <sub>optional</sub><br>
      A folder per project with linked notes, a graph view, a task board, a timeline and
      version history. Turn it off if all you want is the accounts.
    </td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/icons/roblox.svg" width="48" alt=""></td>
    <td valign="top">
      <b>Roblox development</b> <sub>optional</sub><br>
      Link experiences and places to a project, give them your own names, and open them in
      Roblox Studio with one click.
    </td>
  </tr>
</table>

Orbit asks what you plan to use it for the first time you open it, and only shows those
parts. You can change this at any time in **App settings**.

## Sharing

Press **Share** in a project and pick what your teammates get:

- **Files only.** Notes, files, the task board and history stay in sync. Everyone uses their own AI accounts.
- **Files and the AI.** The AI profiles you use for the project are shared too, so the whole team
  works with one AI and one context. Teammates see the profile under *Shared with you* and add it with one click.

<p align="center">
  <img src="docs/screenshots/share.jpg" alt="Share dialog with the choice between files only and files and the AI" width="80%">
</p>

Sign-ins are never copied between PCs. AI apps lock a sign-in to the Windows account it was
made on, so a copy would simply log out. Each teammate signs in once in their own window.

Files sync directly between your PCs with Syncthing, which Orbit sets up and verifies for you,
or through a folder you already sync with OneDrive, Dropbox or Google Drive. Nothing goes
through an Orbit server.

### Who used how much

AI providers only report one total per account. Orbit works out each person's share by
recording how much the limit went up while they had that account open. Anything it can't
trace to a person is shown as unknown rather than guessed, and everyone can stop sharing
their usage at any time.

<p align="center">
  <img src="docs/screenshots/team.jpg" alt="Team page showing how much of a shared Claude account each person used" width="88%">
</p>

## Graph

Notes that link to each other are drawn as a map, and every file stays in place and visible
at any zoom. Turn on **orbit mode** in the graph's advanced settings and folders circle the
project like planets, with their files around them, in both the normal and the Universe style.

<p align="center">
  <img src="docs/screenshots/graph.jpg" alt="Project graph in orbit mode" width="88%">
</p>

## Install

1. [Download **OrbitSetup.exe**](https://github.com/Nikstro/orbit-releases/releases/latest/download/OrbitSetup.exe) and run it.
2. Choose where Orbit goes and which shortcuts you want: desktop, Start menu, taskbar.
3. If SmartScreen shows *Windows protected your PC*, choose **More info**, then **Run anyway**.
   The program isn't signed with a paid certificate yet; every update it installs is signature-checked.

Setup needs no administrator rights and keeps Orbit's files out of sight, so only the
shortcut sits on your desktop. Remove Orbit any time from **Settings > Apps > Installed apps**.

Prefer no installer? The [portable zip](https://github.com/Nikstro/orbit-releases/releases/latest/download/Orbit-Windows.zip)
runs from any folder; keep Orbit.exe next to its `app` folder.

**Requirements:** Windows 11 or Windows 10, 64-bit. Windows 11 on ARM works through
x64 emulation. Windows 10 needs the Microsoft Edge WebView2 Runtime, which most PCs
already have; Orbit links to it if it's missing.

## When something doesn't work

Open **App settings** and choose **Check for problems**. Orbit checks the things that
commonly go wrong, such as a missing desktop app, a project folder on a disconnected drive,
a sync connection blocked by a firewall, or limits it can't read, and says what to do about each.

## Updates

You download Orbit once. It checks this repository on startup and every six hours and
installs an update only if it carries a valid Orbit signature. Updates replace program
files only. Profiles, sign-ins, projects and notes are never touched, and the previous
build is kept in `app\previous-builds`. You can turn automatic updates off in **App settings**.

## Privacy

<table>
  <tr>
    <td width="56" valign="top"><img src="docs/icons/privacy.svg" width="48" alt=""></td>
    <td valign="top">
      Everything is stored on your PC in <code>%LOCALAPPDATA%\OrbitDesk</code>. Orbit doesn't
      send your prompts, chats or documents anywhere; a profile simply opens the provider's
      own app or website. There are no analytics. Files that arrive through sync are checked
      one by one, and anything that looks like a disguised program is held for you to review.
    </td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/icons/languages.svg" width="48" alt=""></td>
    <td valign="top">
      Available in English, Deutsch, Español, Русский and Português.
    </td>
  </tr>
</table>

## Questions

<details>
<summary><b>Do I need a separate subscription for each profile?</b></summary>
<br>
A profile is just a separate sign-in. Use whatever accounts and plans you already have;
Orbit doesn't sell or change subscriptions.
</details>

<details>
<summary><b>Can I use the web version instead of the desktop app?</b></summary>
<br>
Yes. Each profile can open either the desktop app or a browser window with its own sign-in.
Services without a desktop app, such as Gemini, always use a browser window.
</details>

<details>
<summary><b>How do I uninstall?</b></summary>
<br>
Open **Settings > Apps > Installed apps**, find Orbit and choose **Uninstall**. It asks whether to
remove your profiles and notes too. If you used the portable zip, delete its folder and, for your
data, <code>%LOCALAPPDATA%\OrbitDesk</code>.
</details>

<details>
<summary><b>Something isn't working.</b></summary>
<br>
<a href="https://github.com/Nikstro/orbit-releases/issues/new">Open an issue</a> with a short
description and, if you can, a screenshot.
</details>

<br>

<sub>This repository holds release files only.</sub>
