# ScreenGuard

> Digital Wellbeing for Linux — screen-time tracking, daily app limits and focus mode, for GNOME Wayland and every X11 desktop.

**ScreenGuard** is a free, privacy-first desktop wellbeing app for Linux. It measures how long you spend in each application, lets you cap how long you can use the apps that steal your attention, and runs Pomodoro focus sessions that block distractions while you work.

Everything stays on your machine. There is no account and no cloud sync. Your screen-time data never leaves your computer; optional anonymous diagnostics (crash traces and a once-daily active-install ping) can be turned off in **Settings → Diagnostics**.

[![Linux](https://img.shields.io/badge/platform-Linux-blue)](https://github.com/adityakrishnan005-a11y/ScreenGuard)
[![License](https://img.shields.io/badge/license-GPLv3-green)](https://github.com/adityakrishnan005-a11y/ScreenGuard/blob/main/LICENSE)
[![Status](https://img.shields.io/badge/status-v0.1.1%20stable-green)](https://github.com/adityakrishnan005-a11y/ScreenGuard/releases)

---

## Start here

| I want to… | Go to |
|---|---|
| Install it | [Installation](Installation) — APT, Copr, Arch, `.deb`, `.rpm` or tarball |
| Set it up in 5 minutes | [Getting Started](Getting-Started) |
| See what it does | [Features](Features) |
| Understand how it works | [Architecture](Architecture) |
| Fix something that is broken | [Troubleshooting](Troubleshooting) |
| Know what is coming | [Roadmap](Roadmap) |
| Give feedback | [Feedback](Feedback) |

> **Package repositories are stable-only.** The APT, Arch and Copr repositories only carry stable releases, so betas are not delivered by your package manager. Pre-release packages are available from [GitHub Releases](https://github.com/adityakrishnan005-a11y/ScreenGuard/releases), and every beta's source is public on the [`beta` branch](https://github.com/adityakrishnan005-a11y/ScreenGuard/tree/beta).

> **Next milestones:** v1.2 is a major UI and experience refresh; v1.5 targets a C port of the daemon. See [Roadmap](Roadmap).

---

## Features

### Digital Wellbeing Dashboard

See today's screen time next to your 30-day totals and daily average, with an interactive weekly bar chart, an app-share donut chart and a per-day breakdown of every tracked application.

![Dashboard](images/dashboard.png)

### Day-by-day history

Slide back week by week and tap any bar in the chart to open that specific day's app breakdown.

![Week navigation](images/week_history_prev.png)

### Daily app limits

Set a daily cap per application — presets of 30m, 1h, 2h, 4h or any custom value. You get a desktop warning at 90% of the limit, and a full lockout screen at 100% with the option to add 15 minutes, edit the limit or return to the dashboard.

![App limit dialog](images/app_limit_dialog.png)

### Focus Mode

An animated Pomodoro timer (15m, 25m, 45m, 60m or custom) with a live countdown ring. Pick the apps that distract you and ScreenGuard minimises them if they open during a session. Focus sessions can loop automatically through several work/break cycles.

![Focus Mode with app picker](images/focus_mode_timer.png)

*Window transparency is done by Blur My Shell.*

![Distraction blocker](images/focus_mode_blocker.png)

### Steam and Proton games

Steam games resolve to their real names from your library manifests, with per-game icons from your icon theme. Usage is tracked like any other app, and limits and focus rules apply to games too.

### Daily goals, sounds and themes

Set a daily screen-time target from the dashboard and get milestone alerts as you approach it. Choose one of three built-in sound themes — Gentle Chime, Classic Bell, Digital Alert — or drop in your own audio file, and switch between adaptive, light and dark themes.

### Private and local by design

Session logs live in SQLite on your own machine. No cloud sync, no accounts, and no usage data leaves your machine.

---

## Support matrix

| Desktop environment | Session type | Status |
|---|---|---|
| GNOME (Fedora, Ubuntu, Debian, Arch) | Wayland | Supported natively via the ScreenGuard GNOME Shell extension |
| Any X11 desktop (GNOME, KDE, XFCE, MATE, Cinnamon, LXQt, i3, Openbox…) | X11 | Supported out of the box |
| KDE Plasma | Wayland | Not yet — planned |
| Hyprland / Sway | Wayland | Not yet — planned |

X11 window tracking is in active community testing. When you report an X11 bug, please attach a screenshot or video and name your desktop environment and version.

---

## Project pages

| Page | What it covers |
|---|---|
| [About ScreenGuard](About) | What the project is for, and what it deliberately is not |
| [Installation](Installation) | Every supported install path |
| [Getting Started](Getting-Started) | Daemon, shell extension, first limits and first focus session |
| [Features](Features) | Every feature in detail |
| [Architecture](Architecture) | GUI, daemon, GNOME extension, X11 backend and the database |
| [Troubleshooting](Troubleshooting) | Symptom-by-symptom fixes |
| [Roadmap](Roadmap) | Shipped, in progress and planned work |
| [Feedback](Feedback) | How to reach the maintainer |
| [Development](Development) | Build and run from source |
| [Packaging and Releases](Packaging-and-Releases) | How the packages and repositories are produced |
| [Contributing](Contributing) | How to help, and the rules of the road |

---

**License** — GPLv3. Maintained by [Aditya Krishnan](https://github.com/adityakrishnan005-a11y).
