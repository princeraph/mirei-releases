<div align="center">

<img src="img/mark.svg" width="88" height="88" alt="Mirei">

# Mirei

**Finish your day, not your list.**

A task manager for Windows that plans your day within your real hours,
tells you when it overflows, and puts the rest away for later.
Your tasks stay on your computer.

[![Latest release](https://img.shields.io/github/v/release/princeraph/mirei-releases?label=release&color=ece6dc&labelColor=050505)](https://github.com/princeraph/mirei-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-ece6dc?labelColor=050505)](#install)
[![Price](https://img.shields.io/badge/price-free-ece6dc?labelColor=050505)](#faq)

[**Download for Windows**](https://github.com/princeraph/mirei-releases/releases/latest/download/Mirei-Setup.exe)
&nbsp;·&nbsp; [Website](https://princeraph.github.io/mirei-releases/)
&nbsp;·&nbsp; [Release notes](https://github.com/princeraph/mirei-releases/releases)
&nbsp;·&nbsp; [Français](#français)

<br>

<img src="img/today.webp" width="900" alt="Mirei’s Today screen: the day plan as a dial from 9:00 to 18:00, with meetings, the current task and today’s list.">

</div>

## Contents

- [Features](#features)
- [Install](#install)
- [Updates](#updates)
- [Privacy](#privacy)
- [FAQ](#faq)
- [About this repository](#about-this-repository)

## Features

| | |
|---|---|
| **Today, on one dial** | The day plan follows your working hours, breaks and meetings, and tells you when the day overflows. One click moves, swaps or removes a block, and free time can take a task. |
| **Inbox** | Capture anything with <kbd>Ctrl</kbd> <kbd>K</kbd>. Mirei suggests where each thing goes and says why. You have the last word. |
| **Calendar** | Year, month and week. Drag a task to another day or hour. Google calendars show alongside, read-only, through their private iCal link. |
| **One task window** | Every field is edited where you read it. Subtasks open beside the task, and files can be attached. <kbd>Ctrl</kbd> <kbd>Z</kbd> undoes the last twenty actions. |
| **Reminders** | A card tells you when a block starts. What you missed while Mirei was closed comes back as one card. |
| **Your real pace** | Estimates are compared with the time measured, and the plan corrects its durations after five timed tasks. |
| **Quiet by default** | One suggestion a day at most, never at night. |
| **History and trends** | Every finished task is kept, and the weekly recap fits in four numbers. |
| **Sync between PCs** | Optional, with an account. When two PCs change the same task, Mirei merges the changes, or asks you. |
| **Ask Mirei** | An assistant beside your list, on a local model (Ollama) or an online provider. |

<p align="center">
  <img src="img/inbox.webp" width="440" alt="Mirei’s Inbox with three captured ideas.">
  <img src="img/week.webp" width="440" alt="A week in Mirei’s calendar.">
</p>

## Install

Windows 10 or 11, 64-bit.

1. Download [`Mirei-Setup.exe`](https://github.com/princeraph/mirei-releases/releases/latest/download/Mirei-Setup.exe) and open it.
2. Windows shows **Windows protected your PC**. Click **More info**, then **Run anyway**.
3. **Install Mirei** opens. Click **Install**. No administrator rights are needed.
4. **Mirei is installed**. Keep **Open Mirei now** ticked, then **Finish**. Mirei is also in the Start menu.

> [!NOTE]
> **Why the warning?** Mirei is a new app, not yet signed with a paid certificate, so Windows doesn’t recognise it yet and says so.

The [website](https://princeraph.github.io/mirei-releases/#install) shows these steps as an animation.

## Updates

Mirei updates itself. When a new version is downloaded, the **Update ready** pill appears at the top of the window: one click restarts Mirei on it. Otherwise it installs when you quit. Choose the **Stable** or **Early** channel in Settings › Updates.

## Privacy

- **On your computer.** Tasks, history and settings are files in `%APPDATA%\Mirei`, backed up every day. The last seven backups are kept.
- **A local assistant, if you want one.** With a local model, nothing leaves your computer. With an online provider, only a short summary is sent, and Settings › Privacy shows it to you word for word.
- **Sealed sync.** Sync is optional. What leaves is sealed with a 24-character key that only your devices know.
- **Nothing loaded from the internet.** No font, script or image is fetched by the app.

## FAQ

<details><summary><b>Is Mirei free?</b></summary><br>Yes. Mirei is free to download and to use.</details>
<details><summary><b>Do I need an account?</b></summary><br>No. An account is only for syncing several PCs.</details>
<details><summary><b>Do I need the internet?</b></summary><br>Not for your tasks or the day plan. The internet is used for updates, sync, Google calendars and an online assistant if you choose one.</details>
<details><summary><b>How do I uninstall Mirei?</b></summary><br>Windows Settings › Apps › Mirei › Uninstall. Your data is kept unless you ask for it to be deleted.</details>
<details><summary><b>Mac, phone?</b></summary><br>Not today. Mirei runs on Windows 10 and 11.</details>

## About this repository

This public repository holds Mirei’s installers ([Releases](https://github.com/princeraph/mirei-releases/releases)) and its download page, served by GitHub Pages. The installed app updates itself from here. The source code is not published.

---

## Français

**Finissez votre journée, pas votre liste.** Mirei planifie votre journée dans vos vraies heures, vous dit quand elle déborde, et range le reste pour plus tard. Vos tâches restent sur votre ordinateur.

**Installer (Windows 10 et 11)**

1. Téléchargez [`Mirei-Setup.exe`](https://github.com/princeraph/mirei-releases/releases/latest/download/Mirei-Setup.exe), puis ouvrez-le.
2. Windows affiche **Windows a protégé votre ordinateur**. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. **Installer Mirei** s’ouvre. Cliquez sur **Installer**. Aucun droit d’administrateur n’est demandé.
4. **Mirei est installée**. Gardez **Ouvrir Mirei maintenant** coché, puis **Fermer**. Mirei est aussi dans le menu Démarrer.

Mirei est une application nouvelle, pas encore signée avec un certificat payant. Windows ne la connaît pas encore, et le dit.

Mirei se met à jour toute seule. Page complète, en français et en anglais : **https://princeraph.github.io/mirei-releases/**

