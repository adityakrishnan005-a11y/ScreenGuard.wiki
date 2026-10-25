# Getting Started

Five minutes from install to a working setup.

---

## 1. Make sure the daemon is running

ScreenGuard has two processes: the **GUI** you interact with, and the **daemon** that watches which application is in the foreground, records usage and enforces limits. The daemon is the important one.

```bash
systemctl --user enable --now screenguard
systemctl --user status screenguard
```

You want to see `active (running)`. If it says `inactive`, see [Troubleshooting](Troubleshooting).

> On first launch the GUI offers to set this up for you — "Run Permanently" enables autostart at login, which is what most people want. While the daemon is stopped, a red banner stays pinned across every screen so you cannot miss that tracking has stopped.

---

## 2. Let it see your windows

### GNOME Wayland

Wayland does not let ordinary applications ask which window is focused. ScreenGuard ships its own GNOME Shell extension for that.

```bash
gnome-extensions enable screenguard@screenguard.app
gnome-extensions list --enabled | grep screenguard
```

Also make sure accessibility (AT-SPI) is enabled — ScreenGuard uses it to identify applications:

```bash
sudo /usr/share/screenguard/enable_fedora_a11y.sh   # once
```

### X11

Nothing to do. ScreenGuard reads the active window through the standard EWMH `_NET_ACTIVE_WINDOW` property.

Install the helper tools for enforcement:

```bash
sudo apt install xdotool xorg-xprop xprintidle
```

---

## 3. Check that tracking works

Open **ScreenGuard** and look at the dashboard. Within a minute of switching between applications, the bar chart and the app list should fill in.

If everything shows as `unknown`, jump to [Troubleshooting → Tracking shows "unknown"](Troubleshooting).

---

## 4. Set your first daily limit

1. Open **Settings → Limits & Pomodoro**, or use the app-limit dialog from the dashboard.
2. Pick an application and a cap — 30m, 1h, 2h, 4h, or type your own.
3. At **90%** of the limit you get a desktop warning.
4. At **100%** the window is minimised and a lockout screen appears. From there you can add 15 minutes, edit the limit, or go back to the dashboard.

![App limit dialog](images/app_limit_dialog.png)

Limits are stored per application, so a limit on Firefox never touches your editor.

---

## 5. Run your first focus session

1. Open the **Focus Mode** tab.
2. Choose a duration — 15m, 25m, 45m, 60m or a custom value.
3. Select the apps that distract you. They are minimised automatically if they open during the session.
4. Press **Start Focus Session**.

![Focus Mode with app picker](images/focus_mode_timer.png)

*Window transparency is done by Blur My Shell.*

![Distraction blocker](images/focus_mode_blocker.png)

You can **pause** and **resume** a session, and **cancel** it. If you use long sessions, turn on the Pomodoro loop in Settings → Limits & Pomodoro to chain several work/break cycles automatically. App blocking is suspended during breaks — open whatever you like while you are on one.

---

## 6. Set a daily goal

Tap **Set daily goal** on the dashboard hero card and pick your screen-time target. ScreenGuard alerts you at 50%, at 100%, and every 50% beyond that, so you find out while there is still time to do something about it.

---

## Where your data lives

```
~/.local/share/screenguard/
├── usage.db        ← your screen-time history (SQLite, WAL mode)
├── daemon.lock     ← single-instance lock
├── daemon_heartbeat
└── crashes/        ← local crash logs (only if something crashed)
```

Nothing is uploaded. The database is yours to inspect with any SQLite tool:

```bash
sqlite3 ~/.local/share/screenguard/usage.db ".tables"
sqlite3 ~/.local/share/screenguard/usage.db \
  "select app_name, sum(duration_ms)/60000 as minutes from sessions group by app_name order by minutes desc limit 10;"
```

To start completely fresh, stop the daemon and delete the database:

```bash
systemctl --user stop screenguard
rm -f ~/.local/share/screenguard/usage.db*
```

---

## Optional: the in-app updater

**Settings → Updates** checks GitHub Releases once a day and can download and install a new version in place — `.deb` and `.rpm` through `pkexec`, tarballs through the bundled `install.sh`. Turn off *Check for updates* if you prefer managing versions with your package manager.

---

Related: [Installation](Installation) · [Features](Features) · [Troubleshooting](Troubleshooting)
