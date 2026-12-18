# Omarchy Setup Report (Omarchy 4.6.1) — `shockwave` machine

> **Audience:** AI agents (and humans) who need to reproduce this exact Omarchy setup on a fresh Omarchy install.
> **Generated:** 2026-12-19, by auditing the live system: the pacman log, `pacman -Qqe`, the Omarchy package defaults in `/usr/share/omarchy`, cached Omarchy 4.0.6, 4.5.0 and 4.6.1 packages, and a diff of `~/.config` against the defaults.
> **Refreshed:** 2026-12-19, after the `omarchy update` to **4.6.1-1** finished. The first audit ran while that update was still in progress. The update's migrations removed Nautilus, Evince, imv and the Yaru icons, added `omarchy.mv7plus` to the bar, hid the dock, and switched the login manager to greetd. Those changes are marked **(4.6.1 migration)** below.
> **Method:** Each item below was checked against the shipped Omarchy defaults, so it is a *real user change*. Things that only differ because Omarchy's templates changed between versions, or because an Omarchy migration ran, are labelled as such and are **not** user changes.

---

## 0. TL;DR for agents (one-tap order of operations)

1. Install Omarchy normally. Then run `omarchy update` until it is current.
2. Run the **install script** in §9. It is idempotent and handles packages, removals, defaults, plugins, the VS Code extensions and the config edits.
3. Copy the **files that cannot be downloaded** (§7.6, custom Aether themes) from the old machine if they are available.
4. Do the **manual / secret steps** (§10): `gh auth login`, the opencode API key, Steam/Spotify/Discord logins, and the Packet Tracer download.
5. Run the **verification checklist** (§11).

---

## 1. System facts

| Item | Value |
|---|---|
| Hardware | HP Laptop 14-ck0xxx, Intel Core i3-8130U, Intel UHD 620 (Kaby Lake-R), no NVIDIA |
| Display | `eDP-1` 1366x768@60, scale 1 |
| Kernel | `linux-omarchy` 7.3.8-4 (plus `linux-omarchy-headers`, and `linux-omarchy-xpadneo` added by the 4.6.1 update) |
| Bootloader | Limine + Snapper (Omarchy default). The 4.6.1 update also installed `omarchy-boot-secure` / `sbctl`. |
| Login manager | **greetd** (enabled). `sddm` is still installed but **disabled** (4.6.1 migration). |
| Omarchy version | First installed **4.0.4-1** on 2026-10-03. **4.6.1-1** now (the update finished on 2026-12-19). |
| Timezone / locale | `Asia/Dhaka`, `LANG=en_US.UTF-8`, keymap `us` |
| User / shell | `shockwave`, bash. `~/.bashrc` is the unmodified Omarchy default. |
| User groups added manually | `wireshark` (`sudo gpasswd -a $USER wireshark`), `vboxusers` (`sudo usermod -aG vboxusers $USER`) |
| pacman repos | `[omarchy]`, `[core]`, `[extra]`, `[multilib]` (all default) |

---

## 2. Default Omarchy apps the user REMOVED

### 2.1 Packages removed by the user
Removed on 2026-10-03 with `pacman -Rns --noconfirm foot obsidian tmux lazygit`:

| Package | What it is | Replacement used |
|---|---|---|
| `foot` | Omarchy's default terminal | `kitty`, set as default terminal |
| `obsidian` | Notes app | none |
| `tmux` | Terminal multiplexer | none (Omarchy's `herdr` is still installed) |
| `lazygit` | Git TUI | none |

Cleanup removals (2026-10-19, not real app choices; no need to replicate): `whatsapp-linux-desktop-bin-debug`, `hyprwayland-scanner`, `gst-plugin-gtk`, `electron43`.
`npm` was installed and removed again on 2026-10-03; it is not needed.

### 2.2 Default web apps removed by the user
Omarchy ships these `.desktop` web apps into `~/.local/share/applications/`. The user **deleted**:

- **Discord** (`Discord.desktop`), replaced by the native `discord` package
- **WhatsApp** (`WhatsApp.desktop`), replaced by the native AUR `whatsapp-linux-desktop-bin`

Kept: Basecamp, Google Contacts, Google Maps, Google Messages, Google Photos, HEY, X, YouTube, Zoom.
`Docker.desktop` (Omarchy default, present since install) is also kept.
The 4.6.1 update added **Game Vibes** on this machine. It also wrote a `foot.desktop` launcher even though `foot` is not installed, which left a dead "Foot" entry in the launcher. That file was deleted on 2026-12-19; delete it on a new machine too if it appears.
A *fresh* 4.6.1+ install ships more default web apps (ChatGPT, DeepSeek, Qwen, Netflix, Bilibili, Weibo, Amap, Spotify web, and others). The update did not add these here. **Keep or remove them at your discretion; this report does not ask for their removal.**

### 2.3 Dock apps unpinned by the user
The default dock pinned `org.gnome.Nautilus`, `chromium`, `foot`, `omacalc`, `omawrite`, `X` and `YouTube`. The user **unpinned Nautilus, Chromium and Foot**. The resulting dock is `omacalc, omawrite, X, YouTube`.

### 2.4 NOT user removals (do not replicate as removals)
- `tensaku`, `dua-cli` and `power-profiles-daemon` were removed by **Omarchy migrations**. They were replaced by `omasnap`, `disktree-bin` and `omarchy-power-profiles-daemon`.
- **(4.6.1 migration)** removed `nautilus`, `nautilus-python`, `sushi`, `evince`, `imv`, `mpv-mpris` and `yaru-icon-theme`, along with GNOME libraries that nothing else used (`gjs`, `gnome-desktop-4`, `gnome-autoar`, `localsearch`, `xdg-user-dirs-gtk`, `yt-dlp-ejs`). Their replacements are **`folio`** (file manager, now the `inode/directory` default), **`papers`** (PDF) and **`omaview`** (images). The same update also installed `fantasi`, `flowtunes`, `omarchy-local-ai`, `omarchy-screensaver`, `qtengine`, `pi-coding-agent`, `podman`, `kmscon`, `cmake` and others, plus pacman builds of `claude-code`, `github-cli`, `openai-codex` and `github-copilot-cli`. All of this is Omarchy's doing, not the user's.
- `fcitx5-table-extra` and `superwhisper-bin` are in current defaults but were **never installed**. They were added to Omarchy after this machine was installed, so the user did not remove them. Let Omarchy decide.
- No dictation backend is configured (`omarchy default dictation` → none).

---

## 3. Apps / software the user INSTALLED (beyond Omarchy defaults)

All of these are explicitly installed (`pacman -Qqe`) and appear in no Omarchy default list. Dates come from the pacman log.

### 3.1 From repos (`pacman` / `omarchy pkg add`)
| Package | Repo | Installed | Purpose / notes |
|---|---|---|---|
| `visual-studio-code-bin` | omarchy | 2026-10-03 | VS Code. Installed via `omarchy install editor vscode`. **Default editor = `code`** |
| `brave-bin` | omarchy | 2026-10-03 | Brave. Installed via `omarchy install browser brave`. **Default browser = Brave** |
| `kitty` | extra | 2026-10-03 | Terminal. Installed via `omarchy install terminal kitty`. **Default terminal = kitty** |
| `pnpm` | extra | 2026-10-03 | Node package manager (no global pnpm packages installed) |
| `discord` | extra | 2026-10-03 | Native Discord, replacing the web app |
| `opencode` | omarchy | 2026-10-03 | opencode AI CLI (pacman build; mise also provides it, see §3.4) |
| `cool-retro-term` | extra | 2026-10-05 | Retro terminal (bound to `SUPER+SHIFT+RETURN`) |
| `wireshark-qt` | extra | 2026-10-12 | Plus user added to the `wireshark` group |
| `spotify` | omarchy | 2026-10-12 | Spotify desktop |
| `fuse2` | extra | 2026-10-12 | Needed for the Packet Tracer AppImage |
| `yazi` | extra | 2026-10-16 | Terminal file manager |
| `lib32-vulkan-intel` | multilib | 2026-10-22 | 32-bit Vulkan for Steam |
| `steam` | omarchy | 2026-10-22 | Steam |
| `ethtool` | extra | 2026-11-02 | NIC tool |
| `virtualbox`, `virtualbox-host-dkms` | extra | 2026-11-02 | Plus user added to the `vboxusers` group |
| `bind` | extra | 2026-11-07 | Provides `nslookup` / `dig` |
| `vulkan-tools` | extra | 2026-11-27 | `vulkaninfo` and friends. Installed with `vulkan-icd-loader vulkan-mesa-implicit-layers lib32-vulkan-icd-loader lib32-vulkan-mesa-implicit-layers` |

`bison` and `flex` were also installed by hand (2026-11-02 and 2026-11-06). They are now dependencies of `base-devel`, so no explicit action is needed.

### 3.2 From the AUR (`yay` / `omarchy pkg aur add`)
| Package | Notes |
|---|---|
| `whatsapp-linux-desktop-bin` | Native WhatsApp, replacing the web app |
| `packettracer` (9.0.1) | Cisco Packet Tracer. The AUR package needs the official installer, downloaded manually from Cisco NetAcad (login required) into the yay build dir. See §10. |

### 3.3 Packet Tracer custom launcher (user-created)
`~/.local/bin/packettracer` (mode 755). It forces XWayland because Packet Tracer's Qt does not work well on Wayland:
```sh
#!/bin/sh
export QT_QPA_PLATFORM=xcb
exec /usr/lib/packettracer/packettracer.AppImage "$@"
```
`~/.local/share/applications/packettracer.desktop`:
```ini
[Desktop Entry]
Name=Cisco Packet Tracer
Comment=Network simulation tool
Exec=/home/shockwave/.local/bin/packettracer %f
Terminal=false
Type=Application
Categories=Network;Education;
Icon=packettracer
MimeType=application/x-pkt;application/x-pka;application/x-pkz;
```
Packet Tracer creates `CiscoPacketTracer-9.0.1.desktop` and `CiscoPacketTracerPtsa-9.0.1.desktop` itself on first run, and registers MIME handlers for `.pkt/.pka/.pkz/.pksz` and `x-scheme-handler/pttp`.

### 3.4 Developer tooling via mise (Omarchy-managed, user-activated)
Omarchy declares these as *lazy* mise tools in `/etc/mise/conf.d/omarchy-tools.toml`. They install on first use. The user has **actually used and installed**: `claude` (Claude Code), `codex`, `copilot`, `opencode`, `gh`, `node`. Since 4.6.1, Omarchy also installs `claude-code`, `github-cli`, `openai-codex` and `github-copilot-cli` as pacman packages, so `claude` and `gh` resolve to `/usr/bin`.
**Node.js** is present twice. mise runs `node` 26.13.0 (the shim comes first on `PATH`). Pacman also has `nodejs` 26.13.1, pulled in as a dependency during the 4.6.1 update (by `playwright-cli`, `npm` and others).
`~/.config/mise/config.toml` now has `[settings.upgrade]` plus `[tools] node = "26.13.0"`. The node pin was written at 02:32 on 2026-12-19, in the middle of the update, so it was not a deliberate user change. (No Omarchy migration file contains that pin, so exactly what wrote it is unknown.) To reproduce this machine, run `mise use -g node@26.13.0`; otherwise running `node` once is enough. Run each other tool once too (e.g. `claude`, `gh`), or `mise use -g gh` to pre-install.

### 3.5 VS Code extensions installed by the user
These exclude the theme extensions that Omarchy installs automatically on theme switch (nord, hackerman, catppuccin, tokyo-night, noctokai, gruvbox, ocean-green, rose-pine, lumon, retro-82, kanagawa, ship-at-sea, matteblack, `local.omarchy-theme`):
```
bradlc.vscode-tailwindcss
burkeholland.simple-react-snippets
dsznajder.es7-react-js-snippets
rodrigovallades.es7-react-js-snippets
eamodio.gitlens
esbenp.prettier-vscode
formulahendry.auto-rename-tag
ms-python.python
ms-python.vscode-pylance
ms-python.debugpy
ms-python.vscode-python-envs
ms-vscode.cpptools-extension-pack
ms-vscode.cpptools
ms-vscode.cpptools-themes
ms-vscode.cmake-tools
ms-vscode.cpp-devtools
postman.postman-for-vscode
prisma.prisma
rangav.vscode-thunder-client
sst-dev.opencode
theodevelop.bison-flex-lang
usernamehw.errorlens
vscode-icons-team.vscode-icons
```

### 3.6 Packages that came from OLDER Omarchy defaults (still installed, gone from newer defaults)
A fresh install of a newer Omarchy will **not** include these. Install them to match this machine.
- Dropped after 4.0.4 (present since install day): `clang`, `llvm`, `kdenlive`, `lazydocker`, `obs-studio`, `xournalpp`
- Dropped from defaults in 4.6.1 and **still installed** here: `chromium`, `moonlight-qt`, `mpv`, `noto-fonts-cjk`, `ttf-ia-writer`, `udiskie`, `xorg-xsetroot`, `sddm` (disabled)
  - **Do NOT install `sddm` on 4.6.1+.** Omarchy moved to `greetd`; let Omarchy manage the login manager.
- Dropped in 4.6.1 and **removed here by the migration** (do NOT reinstall): `nautilus`, `nautilus-python`, `sushi`, `evince`, `imv`, `mpv-mpris`, `yaru-icon-theme`
  - The GTK icon theme fell back to `Adwaita` once Yaru was removed.
  - The user's `SUPER+E` binding used to run `nautilus`. It was switched to Folio on 2026-12-19 (§5).

---

## 4. Defaults changed (`omarchy default …`)

| Setting | Omarchy default | User value | Command |
|---|---|---|---|
| Terminal | foot | **kitty** | `omarchy install terminal kitty` (installs and sets `~/.config/xdg-terminals.list` → `kitty.desktop`) |
| Browser | chromium | **Brave** | `omarchy install browser brave` then `omarchy default browser brave` |
| Editor | nvim | **code** (VS Code) | `omarchy default editor code` |
| Coding agent | none | **claude** | `omarchy default agent claude` |
| Theme | tokyo-night | **Jade Horse** (stock, new in 4.6.1), background `03-carved-jade-horse.webp` (stock). Was Tokyo Night / `2-quattro.webp` before the update. | `omarchy theme set jade-horse`, then set the background (§10) |
| File manager | folio (4.6.1+) | folio (`inode/directory` → `folio.desktop`) | none |
| Monospace font | JetBrainsMono Nerd Font | unchanged | — |
| GTK | — | `Adwaita-dark`, icons `Adwaita` (Yaru was removed by the 4.6.1 migration), `prefer-dark` | set by the theme; no action |

`~/.config/mimeapps.list` (result of the browser default plus app registrations):
```ini
[Default Applications]
text/html=brave-browser.desktop
x-scheme-handler/http=brave-browser.desktop
x-scheme-handler/https=brave-browser.desktop
x-scheme-handler/about=brave-browser.desktop
x-scheme-handler/unknown=brave-browser.desktop
x-scheme-handler/mailto=HEY.desktop
x-scheme-handler/pttp=CiscoPacketTracerPtsa-9.0.1.desktop
application/x-pka=CiscoPacketTracer-9.0.1.desktop
application/x-pkt=CiscoPacketTracer-9.0.1.desktop
application/x-pkz=CiscoPacketTracer-9.0.1.desktop
application/x-pksz=CiscoPacketTracer-9.0.1.desktop
x-scheme-handler/claude-cli=claude-code-url-handler.desktop
```
(`claude-code-url-handler.desktop` is created by Claude Code itself. The Packet Tracer entries are created by Packet Tracer.)

---

## 5. Custom hotkeys (Hyprland, `~/.config/hypr/bindings.lua`)

| Key | Omarchy default | User's binding |
|---|---|---|
| `SUPER + W` | Close window | **Unbound** |
| `SUPER + Q` | Close window | Close window (re-declared explicitly) |
| `SUPER + B` | *(none)* | **Launch Brave** (`brave`) |
| `SUPER + E` | *(none)* | **File manager** (Folio, via `{ omarchy = "files" }`). Was `nautilus` until 4.6.1 removed it. |
| `SUPER + F` | Full screen | **Maximize window, toggle** (keeps bar/gaps) |
| `SUPER + SHIFT + F` | File manager (Nautilus) | **True fullscreen, toggle** |
| `SUPER + SHIFT + RETURN` | Browser | **cool-retro-term** |

All other Omarchy default bindings are unchanged. For example, `SUPER + RETURN` opens the terminal (kitty), `SUPER + SHIFT + B` opens the default browser (Brave), and `SUPER + ALT + F` is full width.

Append this exact block to the **end** of `~/.config/hypr/bindings.lua` (verbatim from the machine):
```lua
--customs--

-- Move "close window" from SUPER+W to SUPER+Q
hl.unbind("SUPER + W")
o.bind("SUPER + Q", "Close window", hl.dsp.window.close())

--Browser bind--
hl.unbind("SUPER + SHIFT + RETURN")
o.bind("SUPER + B", "Brave", hl.dsp.exec_cmd("brave"))

--file manager--
hl.unbind("SUPER + SHIFT + F")
o.bind("SUPER + E", "File manager", { omarchy = "files" })

--window fullscreen--
hl.unbind("SUPER + F")
hl.unbind("SUPER + SHIFT + F")

o.bind("SUPER + F", "Maximize window", hl.dsp.window.fullscreen({ mode = "maximized", action = "toggle" }))
o.bind("SUPER + SHIFT + F", "Fullscreen window", hl.dsp.window.fullscreen({ mode = "fullscreen", action = "toggle" }))

--cool-retro-term--
o.bind("SUPER + SHIFT + RETURN", "Retro Term", hl.dsp.exec_cmd("cool-retro-term"))
```
Verified live with `hyprctl binds` on 4.6.1: `SUPER+W` has no binding, and the six bindings above are registered. `hyprctl configerrors` reports nothing.
`SUPER + E` ran `nautilus` until 4.6.1 removed it. It now uses `{ omarchy = "files" }`, which always opens Folio.

---

## 6. Hyprland look, input and monitor changes

### 6.1 `~/.config/hypr/input.lua` — append
```lua
-- Natural scrolling
hl.config({
  input = {
    touchpad = {
      natural_scroll = true,
    },
  },
})

-- Enable touchpad gestures for changing workspaces.
hl.gesture({ fingers = 3, direction = "horizontal", action = "workspace" })

--customs--
hl.config({
  input = {
    kb_options = "shift:both_capslock_cancel",
    sensitivity = 0.3,
  },
})
```
- Natural (inverted) touchpad scrolling is on.
- A 3-finger horizontal swipe switches workspaces. In the default file this line is commented out; if the target file already contains it uncommented, do not duplicate it.
- **4.6.1+:** Omarchy now ships its own default touchpad gestures, and Hyprland rejects a second gesture on the same fingers and direction. Keep the user's gesture by turning the defaults off in `~/.config/hypr/hyprland.lua`, **above** the line that requires `default.hypr.omarchy`:
  ```lua
  -- Your own gestures replace Omarchy's defaults.
  omarchy_default_gestures = false
  ```
  On this machine a 4.6.1 migration added this line automatically.
- `kb_options = "shift:both_capslock_cancel"` **replaces** Omarchy's default kb_options. Effect: pressing both Shifts cancels Caps Lock, and the Omarchy Shift/Caps compose and Alt-Alt layout toggle options are **not** active.
- Pointer sensitivity is `0.3`.

### 6.2 `~/.config/hypr/looknfeel.lua` — append
```lua
hl.config({
  general = {
    border_size = 0,
  },
})

hl.config({
  decoration = {
    rounding = 8,
    dim_inactive = true,
    dim_strength = 0.15,

    active_opacity   = 0.95,
    inactive_opacity = 0.90,

    blur = {
      enabled  = true,
      size     = 2,
      passes   = 1,
      vibrancy = 0.1696,
    },
  },
})
```
In short: no window borders, rounded corners of 8, unfocused windows dimmed 15%, all windows slightly translucent (0.95 active / 0.90 inactive), and light blur.

### 6.3 `~/.config/hypr/monitors.lua` — resulting state
```lua
local omarchy_gdk_scale = 1
local omarchy_monitor_scale = 1

hl.env("GDK_SCALE", tostring(omarchy_gdk_scale))
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = omarchy_monitor_scale })
hl.monitor({ output = "eDP-1", mode = "preferred", position = "auto", scale = 1 })
```
The user's own addition is the explicit `eDP-1` line at scale 1. `GDK_SCALE=1` and scale `1` were the 4.0.x defaults. Newer Omarchy defaults to `scale = "auto"` and `GDK_SCALE = 2`. **Set both to 1** to reproduce this machine; on a 1366x768 panel, GDK_SCALE 2 would make X11/GTK apps huge.

### 6.4 Files with no user-visible change
- `hypr/autostart.lua` has only a *commented* `hyprsunset` line, so it does nothing. Night light stays off (default).
- `hypr/hyprsunset.conf` and `hypr/xdph.conf` equal the defaults. `hypr/hyprland.lua` equals the default except for `omarchy_default_gestures = false` (§6.1).

---

## 7. Omarchy shell / bar / dock / theming

### 7.1 `~/.config/omarchy/shell.json` (complete file — write AFTER the plugins in §7.3 are installed)
```json
{
  "bar": {
    "background": "opaque",
    "layout": {
      "center": [
        {
          "format": "dddd h:mm AP",
          "formatAlt": "d MMMM 'W'ww yyyy",
          "id": "omarchy.clock",
          "verticalFormat": "HH\n—\nmm"
        }
      ],
      "centerBegin": [
        { "id": "omarchy.indicators" }
      ],
      "centerEnd": [
        {
          "cities": [
            { "name": "Dhaka", "zone": "Asia/Dhaka" },
            { "name": "Tokyo", "zone": "Asia/Tokyo" },
            { "name": "Los Angeles", "zone": "America/Los_Angeles" },
            { "name": "New York", "zone": "America/New_York" },
            { "name": "London", "zone": "Europe/London" }
          ],
          "id": "omarchy.elsewhen"
        },
        { "id": "omarchy.weather" },
        { "id": "omaplug" },
        { "id": "omarchy.system-update" }
      ],
      "left": [
        { "id": "omarchy.menu" },
        { "id": "omarchy.workspaces" }
      ],
      "right": [
        { "id": "omarchy.tray" },
        { "id": "omarchy.keyboard-layout" },
        { "id": "pretty.omagen" },
        { "id": "omarchy.agents" },
        { "id": "omarchy.bluetooth" },
        { "id": "omarchy.network" },
        { "id": "omarchy.mv7plus" },
        { "id": "omarchy.audio" },
        { "id": "omarchy.monitor" },
        { "id": "omarchy.power" }
      ],
      "tray": []
    },
    "position": "top"
  },
  "dock": {
    "pinned": ["omacalc", "omawrite", "X", "YouTube"],
    "visibility": "hidden"
  },
  "idle": {
    "lock": 300,
    "screensaver": 150
  },
  "plugins": [
    { "id": "io.github.deunnis.lacquer" }
  ],
  "version": 1
}
```
User changes compared with the default:
- **Clock is 12-hour**: `"dddd h:mm AP"` (default `"dddd HH:mm"`).
- **Elsewhen world clock** has 5 cities: Dhaka, Tokyo, Los Angeles, New York, London.
- **Third-party bar widgets** added: `omaplug` (centerEnd, before system-update) and `pretty.omagen` (right, after keyboard-layout).
- **Dock pinned** is reduced to `omacalc, omawrite, X, YouTube`.
- The **Lacquer** plugin is enabled as a service/panel.
- Idle (screensaver 150s, lock 300s), bar position top and opaque background are all defaults.
- **(4.6.1 migration, not user changes):** `omarchy.mv7plus` was inserted before `omarchy.audio`, and `dock.visibility` was set to `"hidden"` (the dock appears when the pointer reaches the edge).

> A fresh 4.6.1+ default also has `omarchy.camera` in the right section, and its dock pins `folio, omarchy-browser, omarchy-terminal, omarchy-agent, omacalc, omawrite, cliamp, Game Vibes`. Writing the file above reproduces this machine exactly. Alternatively, merge only the user-change bullets into the new default.

### 7.2 `~/.config/omarchy/shell.toml` (shell UI font size; written via Lacquer)
```toml
[font]
base-size = 9
```

### 7.3 Third-party shell plugins (in `~/.config/omarchy/plugins/`)
| Plugin id | Repo | State | Purpose |
|---|---|---|---|
| `io.github.deunnis.lacquer` | https://github.com/Deunnis/omarchy-lacquer | enabled | All-in-one appearance settings app. Installs the hook `~/.config/omarchy/hooks/theme-set.d/lacquer-reapply` itself. |
| `omaplug` | https://github.com/fross100/omaplug | enabled (bar widget) | Plugin manager |
| `pretty.omagen` | https://github.com/prettyletto/omagen | enabled (bar widget) | Generates Omarchy themes from images |
| `tyrsolution.app-launcher` | https://github.com/Tyrsolution/omarchy-app-launcher | **installed but disabled** | App and agent launcher overlay |

Install them with `omarchy plugin add <git-url> --yes`, then `omarchy plugin enable <id>` for the enabled ones. Do **not** enable `tyrsolution.app-launcher`.
Lacquer state: shuffle disabled, schedule disabled, no pinned GTK/icon overrides. Nothing else needs to be carried over.

### 7.4 Hooks
- `theme-set.d/10-owe-sync` was installed by Omarchy (owe wallpaper engine), so there is no action.
- `theme-set.d/lacquer-reapply` is installed by the Lacquer plugin.
- `post-update.d/{install-voxtype,setup-agent,setup-fingerprint}.hook` come from the Omarchy installer, so there is no action.

### 7.5 Theme
- Active: **`jade-horse`** ("Jade Horse", stock theme new in 4.6.1), background **`03-carved-jade-horse.webp`** (stock image from that theme). It was set on 2026-12-19 right after the update; before that the theme was `tokyo-night` with `2-quattro.webp`.
- Git-installed extra theme: **osaka-jade** from https://github.com/Justikun/omarchy-osaka-jade-theme (`omarchy theme install https://github.com/Justikun/omarchy-osaka-jade-theme`). It overrides the stock `osaka-jade` of the same name.

### 7.6 Custom themes generated with Aether (local only — copy them, they cannot be downloaded)
Directories in `~/.config/omarchy/themes/`: **`aether`, `bvb`, `jet`, `palm`, `redred`, `rural`**. Each contains `colors.toml`, `icons.theme`, `backgrounds/` (user images) and a preview. These were generated by the Aether app and exist only on the old machine. Copy them with `rsync -a old:~/.config/omarchy/themes/{aether,bvb,jet,palm,redred,rural} ~/.config/omarchy/themes/`. If the old machine is unavailable, skip this step; Aether (an Omarchy default app) can generate new ones.

---

## 8. App-level config changes

### 8.1 Kitty — `~/.config/kitty/kitty.conf` (append)
```
font_size 7.0
```

### 8.2 Chromium and Brave flags — add the same line to `~/.config/chromium-flags.conf` and `~/.config/brave-flags.conf`
```
--force-device-scale-factor=0.9
```
(Every other line in those files is Omarchy's default.)

### 8.3 Starship prompt — `~/.config/starship.toml` (full replacement; Kali-style two-line prompt)
```toml
add_newline = false
format = "[┌──\\(](green)$username[㉿](bold green)$hostname[\\)](green)[-](green)[\\[](green)[$directory](bold)[\\]](green)[$git_branch](bold green)\n[└─](green)$character"

[username]
show_always = true
format = "[$user]($style)"
style_user = "bold green"
style_root = "bold red"

[hostname]
ssh_only = false
format = "[$hostname]($style)"
style = "bold green"

[directory]
truncation_length = 3
truncation_symbol = "…/"
format = "[$path]($style)"
style = "bold"

[git_branch]
format = " [\\($branch\\)]($style)"
style = "bold green"

[character]
success_symbol = "[❯](bold green)"
error_symbol = "[❯](bold red)"
vimcmd_symbol = "[❮](bold green)"
```

### 8.4 VS Code — `~/.config/Code/User/settings.json`
`update.mode: none` comes from `omarchy install editor vscode`. `workbench.colorTheme` is managed by the Omarchy theme. Everything else is the user's:
```json
{ "workbench.colorTheme": "Tokyo Night",
"update.mode": "none",
"chat.instructionsFilesLocations": {
    ".github/instructions": true,
    ".claude/rules": true,
    "~/.copilot/instructions": true,
    "~/.claude/rules": true,
    "/tmp/postman-collections-post-response.instructions.md": true,
    "/tmp/postman-collections-pre-request.instructions.md": true,
    "/tmp/postman-folder-post-response.instructions.md": true,
    "/tmp/postman-folder-pre-request.instructions.md": true,
    "/tmp/postman-http-request-post-response.instructions.md": true,
    "/tmp/postman-http-request-pre-request.instructions.md": true
},
"workbench.iconTheme": "vscode-icons",
"editor.fontSize": 10,
"chat.editor.fontSize": 10,
"chat.fontSize": 10,
"debug.console.fontSize": 10,
"scm.inputFontSize": 10,
"terminal.integrated.fontSize": 10,
"markdown.preview.fontSize": 10,
"tailwindCSS.rootFontSize": 10,
"terminal.integrated.initialHint": false,
"workbench.editor.empty.hint": "hidden",
"explorer.confirmDelete": false,
"editor.inlineSuggest.edits.allowCodeShifting": "never",
"editor.inlineSuggest.enabled": false
}
```
(The `chat.instructionsFilesLocations` `/tmp/postman-*` entries were added by the Postman extension.) There are no custom VS Code keybindings.

### 8.5 Git — `~/.config/git/config` (appended to Omarchy's default)
```ini
[user]
	name = Sakib Muhtasim
	email = sakif1600@gmail.com
```
The `[credential "https://github.com"]` / `gist` helpers were written by `gh auth setup-git` and point to a version-specific mise path. **Do not copy them.** Run `gh auth login && gh auth setup-git` instead.

### 8.6 opencode — `~/.config/opencode/opencode.json`
The user disabled autoupdate and added a custom OpenAI-compatible provider **"OmniRoute"** pointing to a *local* proxy:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "autoupdate": false,
  "provider": {
    "omniroute": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "OmniRoute",
      "options": {
        "baseURL": "http://localhost:20128/v1",
        "apiKey": "<REDACTED — ask the user>"
      },
      "models": {
        "kr/claude-sonnet-4.5": { "name": "kr/claude-sonnet-4.5" },
        "kr/claude-haiku-4.5": { "name": "kr/claude-haiku-4.5" },
        "kr/minimax-m2.5": { "name": "kr/minimax-m2.5" },
        "kr/glm-5": { "name": "kr/glm-5" },
        "kr/deepseek-3.2": { "name": "kr/deepseek-3.2" }
      }
    }
  }
}
```
Before writing this file, check the first line (`$schema`) against the target's existing default `opencode.json`. The OmniRoute proxy (port 20128) is a separate service and is **not** installed on this machine as a package. Only configure this provider if the user still runs that proxy.

### 8.7 GTK file-chooser bookmarks — `~/.config/gtk-3.0/bookmarks` (originally made in Nautilus; GTK file dialogs still read them)
```
file:///home/shockwave/Downloads Downloads
file:///home/shockwave/Projects Projects
file:///home/shockwave/Pictures Pictures
file:///home/shockwave/Videos Videos
```
(Create `~/Projects` if it is missing.)

### 8.8 Unchanged (verified equal to the defaults; do nothing)
`~/.bashrc`, `btop`, `wireplumber`, `xdg-desktop-portal`, `autostart`, `hyprland-mimeapps.list`, `hyprland-preview-share-picker`, `fcitx5` (single `keyboard-us` IM), `mise/config.toml`, `omarchy/extensions/omarchy-menu.jsonc`, `herdr/config.toml`. Comment-only differences come from older templates. Any other diffs you find in these files are template drift, not user changes.

---

## 9. One-tap install script

Run it as the target user on a fresh, updated Omarchy, in a terminal (it uses `sudo`). It is idempotent: safe to re-run.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "== 1. Remove default apps the user does not use"
omarchy pkg drop foot obsidian tmux lazygit
# Web apps replaced by native apps
omarchy webapp remove Discord  || rm -f ~/.local/share/applications/Discord.desktop
omarchy webapp remove WhatsApp || rm -f ~/.local/share/applications/WhatsApp.desktop

echo "== 2. Install terminal / browser / editor through Omarchy (sets defaults too)"
omarchy install terminal kitty
omarchy install browser brave
omarchy install editor vscode
omarchy default terminal kitty
omarchy default browser brave
omarchy default editor code
omarchy default agent claude

echo "== 3. Repo packages the user added"
omarchy pkg add pnpm discord opencode cool-retro-term wireshark-qt spotify fuse2 yazi \
  steam lib32-vulkan-intel ethtool virtualbox virtualbox-host-dkms bind \
  vulkan-tools vulkan-icd-loader vulkan-mesa-implicit-layers \
  lib32-vulkan-icd-loader lib32-vulkan-mesa-implicit-layers

echo "== 4. Legacy Omarchy defaults still present on the source machine"
omarchy pkg add chromium mpv udiskie noto-fonts-cjk ttf-ia-writer xorg-xsetroot moonlight-qt \
  clang llvm kdenlive lazydocker obs-studio xournalpp
# NOTE: deliberately NOT installing sddm (Omarchy 4.6.1+ uses greetd), nor nautilus/sushi/evince/imv/
# mpv-mpris/yaru-icon-theme: the 4.6.1 migration removed them from the source machine too (folio/papers/omaview replace them).

echo "== 5. AUR packages"
omarchy pkg aur add whatsapp-linux-desktop-bin
# packettracer needs a manual Cisco download first — see §10. Uncomment after that:
# omarchy pkg aur add packettracer

echo "== 5b. Node via mise (pin matches the source machine)"
mise use -g node@26.13.0

echo "== 6. Groups"
sudo gpasswd -a "$USER" wireshark
sudo usermod -aG vboxusers "$USER"

echo "== 7. Shell plugins"
omarchy plugin add https://github.com/Deunnis/omarchy-lacquer --yes
omarchy plugin add https://github.com/fross100/omaplug --yes
omarchy plugin add https://github.com/prettyletto/omagen --yes
omarchy plugin add https://github.com/Tyrsolution/omarchy-app-launcher --yes
omarchy plugin disable tyrsolution.app-launcher || true

echo "== 8. Themes"
omarchy theme install https://github.com/Justikun/omarchy-osaka-jade-theme || true
omarchy theme set jade-horse

echo "== 9. VS Code extensions"
for ext in bradlc.vscode-tailwindcss burkeholland.simple-react-snippets dsznajder.es7-react-js-snippets \
  rodrigovallades.es7-react-js-snippets eamodio.gitlens esbenp.prettier-vscode formulahendry.auto-rename-tag \
  ms-python.python ms-python.vscode-pylance ms-python.debugpy ms-python.vscode-python-envs \
  ms-vscode.cpptools-extension-pack ms-vscode.cpptools ms-vscode.cpptools-themes ms-vscode.cmake-tools \
  ms-vscode.cpp-devtools postman.postman-for-vscode prisma.prisma rangav.vscode-thunder-client \
  sst-dev.opencode theodevelop.bison-flex-lang usernamehw.errorlens vscode-icons-team.vscode-icons; do
  code --install-extension "$ext" --force
done

echo "== 10. Config edits (back up first)"
ts=$(date +%s)
for f in ~/.config/hypr/{bindings,input,looknfeel,monitors}.lua ~/.config/kitty/kitty.conf \
         ~/.config/starship.toml ~/.config/omarchy/shell.json \
         ~/.config/chromium-flags.conf ~/.config/brave-flags.conf; do
  [[ -f $f ]] && cp "$f" "$f.bak.$ts"
done
# Then apply, exactly as documented:
#   §5   -> append the custom block to ~/.config/hypr/bindings.lua 
#   §6.1 -> append to ~/.config/hypr/input.lua, and set omarchy_default_gestures = false in hyprland.lua
#   §6.2 -> append to ~/.config/hypr/looknfeel.lua
#   §6.3 -> set gdk scale 1, monitor scale 1, add the eDP-1 line in ~/.config/hypr/monitors.lua
#   §7.1 -> write ~/.config/omarchy/shell.json   §7.2 -> write ~/.config/omarchy/shell.toml
#   §8.1 -> kitty font_size 7.0   §8.2 -> --force-device-scale-factor=0.9 in chromium/brave flags
#   §8.3 -> write ~/.config/starship.toml   §8.4 -> VS Code settings.json   §8.5 -> git user
#   §8.7 -> gtk-3.0 bookmarks   §3.3 -> Packet Tracer launcher files
grep -q '^--force-device-scale-factor=0.9' ~/.config/chromium-flags.conf || echo '--force-device-scale-factor=0.9' >> ~/.config/chromium-flags.conf
grep -q '^--force-device-scale-factor=0.9' ~/.config/brave-flags.conf    || echo '--force-device-scale-factor=0.9' >> ~/.config/brave-flags.conf
grep -q '^font_size 7.0' ~/.config/kitty/kitty.conf || printf '\nfont_size 7.0\n' >> ~/.config/kitty/kitty.conf
git config --global user.name  "Sakib Muhtasim"
git config --global user.email "sakif1600@gmail.com"

echo "== 11. Dock"
omarchy dock pinned omacalc omawrite X YouTube
omarchy dock visibility hidden

echo "== 12. Validate Hyprland"
hyprctl reload && hyprctl configerrors
echo "Done. Reboot recommended (virtualbox dkms + group membership)."
```
> Agents: apply the step-10 file edits with your file-editing tools, using the exact snippets in §5–§8. Do not overwrite whole Hyprland files on a newer Omarchy; **append** the blocks so the newer template comments stay.

---

## 10. Manual steps (secrets / logins / licensed downloads)
1. `gh auth login` then `gh auth setup-git` (GitHub CLI comes from mise).
2. Ask the user for the OmniRoute API key if they still use it (§8.6). Never commit it.
3. **Packet Tracer:** download `CiscoPacketTracer_901_Ubuntu_64bit.deb` (9.0.1) from Cisco NetAcad (needs a login), place it where the `packettracer` AUR PKGBUILD expects it, and run `omarchy pkg aur add packettracer`. Then create the launcher files from §3.3.
4. Sign in to Brave, Discord, WhatsApp, Spotify, Steam and VS Code sync as needed.
5. Copy the Aether-generated themes (§7.6) if the old machine is available.
6. Set the background: `omarchy theme bg set "$(omarchy theme dir jade-horse)/backgrounds/03-carved-jade-horse.webp"`.

---

## 11. Verification checklist
```bash
pacman -Q foot obsidian tmux lazygit 2>&1 | grep -c "was not found"          # expect 4
ls ~/.local/share/applications/{Discord,WhatsApp}.desktop 2>&1 | grep -c "No such"  # expect 2
cat ~/.config/xdg-terminals.list | grep -v '^#'                              # kitty.desktop
xdg-settings get default-web-browser                                         # brave-browser.desktop or omarchy-browser.desktop (routes to Brave)
omarchy default editor; omarchy default agent                                # code / claude
omarchy theme current                                                        # Jade Horse
xdg-mime query default inode/directory                                       # folio.desktop
systemctl is-enabled greetd                                                  # enabled
omarchy plugin list | grep -E "lacquer|omaplug|omagen|app-launcher"          # enabled, enabled, enabled, disabled
hyprctl binds -j | jq -r '.[] | select(.modmask==64 and .key=="W")' | wc -l  # 0 (SUPER+W unbound)
hyprctl binds -j | jq -r '.[] | .description' | grep -E "Brave|Retro Term|Maximize window|Fullscreen window"
hyprctl configerrors                                                         # empty
id | grep -o -E "wireshark|vboxusers"                                        # both
code --list-extensions | wc -l                                               # >= 23 (+ theme extensions)
```
