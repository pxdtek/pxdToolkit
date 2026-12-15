# pxd App Standard

Every pxd app follows these rules.

1. **Own title bar.** No system title bar. A 38 px dark bar with the app icon, the app name, and minimize / maximize (resizable windows only) / close. Close turns red on hover. Empty space drags the window, double-click maximizes. Dialogs too.
2. **Remembers its window.** Size (if resizable), position and maximized state for every window, restored on next open, and ignored if that spot is no longer on any screen.
3. **Works with pxd Toolkit.**
   - Launching the exe again while it runs opens its window (single instance).
   - Apps with a tray icon read `%APPDATA%\pxd\toolkit.json` → `apps.<AppId>.trayIcon` (default `true`), watch the file and show or hide the icon live. The app's own settings have the same "Show tray icon" switch, writing the same file. With the icon hidden, the app keeps running and its window opens from pxd Toolkit or by starting it again.
   - The Toolkit catalog marks these apps with `"tray": true`.
4. **Own icon** (`BrandIcon.cs`), neon theme, `--self-test` that never shows anything on screen, README with current screenshots.
5. **Moves its own leftovers.** On first run after a rename, an app moves its settings folders and startup entries from its former name (`pxdMigrate` in pxdStandard.cs: `Folder`, `RunEntry`, and the shared toolkit.json). Every move is safe to repeat and never throws. The Toolkit moves install folders the same way.
6. **Updates itself before it opens.** First thing in Main (before the single-instance check): `if (pxdUpdate.BeforeStart("pxdtek/<repo>", "<release asset regex>", args)) return;`. It asks GitHub (4 s at most, skipped offline, for dev builds in bin and for --self-test), installs a newer release in place (SHA-256 checked, running files set aside as *.pxdold and removed next start) and restarts the app with the same arguments. PXD_NO_UPDATE=1 turns it off.

7. **Send feedback.** A "Send feedback" button in the app's settings (and a "Send feedback…" item in the tray menu, for tray apps) opens `pxdFeedback.Show(owner, "<app name>", BrandIcon, () => <app diagnostics>)` from [`pxdFeedback.cs`](pxdFeedback.cs). It sends a ticket to pxd support (`https://pxdtek.com/api/support/tickets`) with the app's name, version and OS. The app's own diagnostics (settings, devices, recent errors; never passwords or keys) go only when the person leaves "Include diagnostic info" ticked, and they can read them first. The person gets a ticket number and a link to its page; the app remembers both in `feedback.json` in its data folder. `PXD_FEEDBACK_URL` points it elsewhere for tests; `--self-test` sends to a stand-in desk on the same computer, never the real one.

   Apps without a settings window put the button where their other actions are (the sidebar foot, the status bar or the toolbar). pxdFeedback.cs also works in a native AOT build (its JSON is source-generated). Apps that aren't Avalonia (Notepad in WPF, Auto Clicker in WinForms) draw the same form in their own look and use `pxdFeedbackCore.cs` for everything else (sending, the saved ticket list, hiding secrets, the stand-in-desk self-test), so their tickets are the same. A PowerShell app (Startup Scanner) posts the same JSON with the same headers itself. `https://pxdtek.com/support` remains the web form for anyone without the app.

Avalonia apps copy [`pxdStandard.cs`](pxdStandard.cs) and [`pxdFeedback.cs`](pxdFeedback.cs) unchanged. Auto Clicker (WinForms) and Startup Scanner (PowerShell/WPF) follow the same rules in their own toolkit.

Tests render windows with Avalonia.Headless only: a window moved far off screen still flashes on screen for a moment.
