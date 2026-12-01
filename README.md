# realhax-desktop

![realhax wallpaper](assets/wallpaper.png)

One script that turns a Linux machine into the **realhax Linux** desktop: dark XFCE, neon red ring wallpaper, top panel, bottom dock, conky "System" / "Lab Info" widgets, alacritty + fish, and a fastfetch card.

## One-shot install

```bash
curl -fsSL https://raw.githubusercontent.com/R3dy/realhax-desktop/main/install.sh | bash
```

Run it as your normal user. It asks for your sudo password once, to install packages. When it finishes, log out, pick **Xfce Session** on the login screen, and log in.

Options go after `bash -s --`:

```bash
curl -fsSL https://raw.githubusercontent.com/R3dy/realhax-desktop/main/install.sh | bash -s -- --no-apps
```

| Option | Effect |
|---|---|
| `--no-apps` | skip VS Code and Wireshark (VS Code needs Microsoft's package repository) |
| `--keep-session` | don't make XFCE the default login session |
| `--skip-packages` | user-level config only, no sudo |
| `--no-wallpaper-text` | use the plain wallpaper, without the overlaid slogans |
| `--no-firefox` | leave Firefox alone: not made the default browser, no dark mode or home page |
| `--lab-persona` | the fastfetch card shows `student@realhax` / `Training VM` instead of your real user and host |
| `--restore` | put back every file the installer replaced |

To read the script before running it:

```bash
git clone https://github.com/R3dy/realhax-desktop && cd realhax-desktop
less install.sh && bash install.sh
```

Primary target: Ubuntu 24.04. The script also has package maps for Debian/Ubuntu derivatives (apt), Fedora (dnf), Arch (pacman) and openSUSE (zypper).

## What it does

| Step | Result |
|---|---|
| Packages (apt / dnf / pacman / zypper) | XFCE 4.18, whiskermenu, conky (Lua/Cairo), Papirus, Inter, alacritty, fish, tmux, fzf, rsvg, sassc (+ VS Code and Wireshark). Packages a distro doesn't have are skipped with a warning. On apt it uses `--no-install-recommends`, so your display manager stays as it is. On Ubuntu releases without an alacritty package (22.04 and older) it adds the alacritty maintainer's `ppa:aslatter/ppa` first. |
| Fonts | JetBrainsMono Nerd Font v3.4.0 (sha256-pinned) if missing |
| fastfetch | pinned 2.40.4 static build if missing; `neofetch` maps to it |
| GTK + xfwm4 theme | Orchis `2025-04-25` (sha256-pinned), red, black tweak, installed as **RealHax-Dark**. Title bar: dark, app icon at the left, thin minimise/maximise glyphs, red close X |
| Panel CSS | a delimited `realhax` block appended to `~/.config/gtk-3.0/gtk.css` (your own rules are kept; re-runs replace only that block). It only targets panel widgets: the large hex logo and red underline on the menu button, white panel icons |
| Icons | **RealHax** theme: inherits Papirus-Dark, adds red folders, red home, realhax logo, terminal icon |
| Wallpaper | `assets/wallpaper.png` (sha256-pinned) with the mockup's text (OFFENSIVE SECURITY TRAINING, LABS / SKILLS / PRACTICE / PROGRESS, REAL SKILLS. …) overlaid by `~/.local/bin/realhax-layout`: an SVG with the image plus JetBrains Mono text, rendered by `rsvg-convert` at **each monitor's exact size**. The text is anchored to the screen edges, so it stays clear of the desktop icons, the conky cards and the dock at any resolution (blocks that don't fit on a small screen are left out). Renders are cached as `wall-WxH.png`. The plain image is kept as `~/.local/share/realhax/wallpaper-raw.png` |
| Panel | top bar: logo + "Applications" menu, a **window list** (every open window, including minimised ones: click to restore, middle-click to close; the active one is underlined red), then display settings, notifications, volume, tray (network), `Mon Oct 26  21:39` clock, power |
| Desktop | Home, Terminal, Tools, Recon, Reports, Trash, in that order in one column at any resolution (positions written to xfdesktop's `icons.screen*.rc`) |
| Dock | a second, rounded xfce4-panel floating 16px above the bottom edge, snapped to bottom-centre so it stays centred when the resolution changes: Terminal (highlighted), Files, Firefox, VS Code, Editor, Wireshark, a shield slot (KeePassXC / Burp / ZAP if installed), app grid. It hides intelligently: when a window overlaps it (a maximised window, say) it slides away instead of covering the window, and comes back when the pointer touches the bottom edge |
| Widgets | one conky Lua/Cairo widget drawing two rounded cards: System (CPU, memory, disk, network graphs) and Lab Info (Attacker turns green when `tun0` is up, IP, OS, uptime, and a clickable **Open Lab Guide** button that opens `$REALHAX_LAB_GUIDE_URL`, default https://app.realhax.io/guide, a redirect on the app that points at the current guide) |
| Dark everywhere | besides XFCE's own theme setting, the GNOME/portal settings that other toolkits read are set dark at each login (`color-scheme` prefer-dark, `gtk-theme` RealHax-Dark), and `~/.config/xdg-desktop-portal/xfce-portals.conf` routes XFCE to the GTK portal backend. Without that, XDG portal 1.18 offers XFCE apps no Settings interface, so Firefox, Electron (VS Code, Chrome), GTK4/libadwaita and snap/flatpak apps drew light title bars and toolbars. Qt apps (Wireshark, KeePassXC) follow the GTK theme on XFCE. `--restore` puts the old gsettings values back |
| Firefox | default browser (links, `text/html`, XFCE's preferred web browser), Firefox's dark (it follows the system, which is set dark; `ui.systemUsesDarkTheme` as a fallback) with websites asked for dark mode, and it opens on **https://app.realhax.io** (set `REALHAX_HOME_URL` to change it). Existing profiles get a delimited block in `user.js` (re-applied at each start); profiles created later get it from `/etc/firefox/policies/policies.json` (needs sudo, so not with `--skip-packages`). Skip all of it with `--no-firefox` |
| Keyboard | Alt+Tab / Shift+Alt+Tab cycle windows, minimised ones included. In a ThinLinc / TigerVNC session with a US layout, AltGr is made a second Alt, because the macOS clients send Option as AltGr; without that, Option+Tab does nothing. Cmd+Tab is taken by macOS itself and never reaches the session |
| Terminal | alacritty RealHax palette; prompt `user@host ~` with a blue path tag and a `❯` line (fish function, or starship via `STARSHIP_CONFIG` inside alacritty). **Ctrl+R** searches history with fzf (also Ctrl+T files, Alt+C cd), since fish before 3.6 has no Ctrl+R |
| tmux | RealHax status bar (red session tag, blue current window, clock, host), red active-pane border, mouse on, windows numbered from 1, new windows open fish. The theme lives in `~/.config/realhax/tmux.conf`; `~/.tmux.conf` gets a delimited block that sources it, and the rest of your tmux.conf is kept |

## Determinism

- Every download is pinned to a version and checked against a sha256. A mismatch aborts the install.
- XFCE settings are written straight to the xfconf XML files, so the first login always looks the same.
- At each XFCE login, `realhax-session-init` points the wallpaper at whatever monitor names that machine has, then watches for screen-size changes (a VM or remote-desktop window being resized, a monitor plugged in, display settings). On each change it re-renders the wallpaper for the new size and reloads conky so the cards go back to the top-right corner. The panels and dock are snapped to screen edges, so XFCE re-anchors them by itself; nothing is placed at fixed pixel coordinates.
- Desktop icon order: xfdesktop 4.18 stores positions per work-area size and falls back to `icons.screen.latest.rc` for a size it hasn't seen. The installer writes the order there and over any per-size file already saved.
- Re-running is safe. Originals are backed up once, the first time a file is replaced, under `~/.local/share/realhax/backup`, and listed in `manifest.txt`.

## Rebuilding

`install.sh` is generated. Edit `tools/install.sh.in`, then run `tools/build.sh`. If you replace `assets/wallpaper.png`, update `WALLPAPER_SHA256` to match.

`tools/preview.sh OUT.png [:DISPLAY] [WxH] [WAIT]` applies the installer to a throwaway HOME, starts XFCE on Xvfb and takes a screenshot.

## Known gaps vs. the mockup

- The dock's terminal highlight is fixed; it doesn't follow the active window. The dock holds launchers only; running and minimised windows are in the top panel's window list.
- The fastfetch logo is truecolor block art, so it's blockier than the mockup's smooth render.
- The "M" shield app in the mock dock isn't a real app; the slot uses KeePassXC, Burp or ZAP if one is installed.
- The network icon comes from your tray applet (nm-applet), so its look depends on the applet.
- The title-bar icon is the app's own icon (Alacritty's logo, not the mock's `>_`).
