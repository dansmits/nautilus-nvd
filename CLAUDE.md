# Nautilus NVD for Linux: notes for Claude Code

`install.sh` handles apt-based systems. On any other distribution, reproduce its steps by hand:
install pcscd + OpenSC + NSS tools; build FreeRDP 3 (`WITH_AAD=ON`, `WITH_XDG_AAD_AUTH_HELPER=ON`,
`WITH_PCSC=ON`, prefix `/opt/freerdp3`, verify the source signature against the fingerprint in
`install.sh`); run `bin/nautilus-fetch-certs <dir>` (downloads and verifies DISA's DoD PKI Only bundle; `--certs` in install.sh passes your own source), then add the `.crt` files from that dir to the system store and to `sql:$HOME/.pki/nssdb` (roots `CT,C,C`,
others `,,`); register OpenSC with `modutil`; install `bin/*`; add connections with
`nautilus-add-connection`. Check a build with
`xfreerdp +buildconfig | tr ' ' '\n' | grep -E 'XDG_AAD|WITH_AAD=|WITH_PCSC='`.

`sudo` does not work through Claude Code's shell: give sudo commands to the user to run in a
normal terminal, one short command per block. Never commit `.rdp`/`.rdpw` files (they hold the
organization's Azure IDs); `.gitignore` excludes them.

## Key connection parameters (Azure Government)
FreeRDP defaults to **commercial** Azure (`login.microsoftonline.com`, `www.wvd.microsoft.com`),
which fails for NVD. `nautilus-connect` builds these options from the `.rdp` file:
```
/azure:tenantid:<aadtenantid from .rdp>,use-tenantid,ad:login.microsoftonline.us,avd-scope:https%3A%2F%2Fwww.wvd.azure.us%2F.default%20openid%20profile%20offline_access,auth-helper:/opt/freerdp3/libexec/freerdp-xdg-aad-helper
/smartcard /dynamic-resolution
/sound:sys:pulse /microphone:sys:pulse        (unless NAUTILUS_NO_AUDIO)
/f /scale-desktop:200 /scale-device:180      (unless NAUTILUS_WINDOWED / NAUTILUS_SCALE)
/floatbar:sticky:off,default:hidden,show:fullscreen   (full screen only, unless NAUTILUS_NO_FLOATBAR)
/dvc:rdpecam,sys:v4l                            (if /dev/video* exists and the build has it, unless NAUTILUS_NO_CAMERA)
```
If FreeRDP's `/azure:` syntax changes in a newer release, check `xfreerdp /help` and update the launcher.

## Headset and webcam
- Redirected through audio and camera channels, **not** `/usb` (urbdrc): AVD hosts generally don't
  support generic USB redirection, and `/smartcard` is a separate channel from it.
- The camera option is `/dvc:rdpecam,sys:v4l`, **not** `/camera`. Without `device:` it enumerates
  every V4L capture node. The build needs `libv4l-dev` and `-DCHANNEL_RDPECAM_CLIENT=ON`; check with
  `xfreerdp /help | grep rdpecam`.
- A webcam that is missing from `lsusb` and `/dev/video*` is a hardware/cabling problem (for example a
  monitor's USB upstream cable or input), not a FreeRDP one.

- **Camera is on by default since 3.34.2.** FreeRDP 3.33.0 aborted (WINPR_ASSERT in
  `Stream_ResetPosition`, from `ecam_dev_send_pending`) when the guest stopped/restarted the stream; the
  kit carried a local patch for it. Stock 3.34.2 survived repeated camera on/off in Teams (2026-12-17),
  so the patch was dropped (see git history if it comes back).
- install.sh records a checksum of `patches/*.patch` in `/opt/freerdp3/.nautilus-patches` and rebuilds
  when it differs.

## Display (checked 2026-12-17, FreeRDP 3.33.0 and 3.34.2)
- **Resizing freezes the session**: maximizing or leaving full screen makes the host send a GFX
  frame with `codecId 1`, which FreeRDP rejects (`Unknown RDPGFX_SURFACE_COMMAND::codecId 1`); the
  graphics channel stops and the window no longer redraws or seems to take clicks. Both versions do
  it. `nautilus-connect` therefore opens full screen (`/f`); `NAUTILUS_WINDOWED=1` opts out.
  Ctrl+Alt+M (or the floatbar's minimize button) is the safe way out; the floatbar's full-screen
  button and Ctrl+Alt+Enter resize and hit this.
- **6K monitor (6144x3456)**: Windows renders at 100% and is unreadable. `nautilus-connect` passes
  `/scale-desktop:200 /scale-device:180` (`NAUTILUS_SCALE=<percent>`, 100 turns it off).
- `patches/freerdp-cached-pointer-missing.patch`: a `Cached Pointer` update naming an empty cache slot
  dropped the connection right after logon (seen on 3.33.0 and 3.34.2); it now keeps the current
  cursor. Not reported upstream yet.
- `patches/freerdp-floatbar-scale.patch`: upstream draws the floatbar in fixed pixels (26 px tall,
  24 px XBM icons, a small core X font), tiny on the 6K screen. The patch multiplies every floatbar
  size, the show/hide trigger zone and the icons by `DesktopScaleFactor / 100` rounded (200% -> 2x,
  max 4x), and asks for a scalable helvetica font at 12 px x scale. At 100% nothing changes.
  Not reported upstream yet.
- **Shortcut does nothing after the browser sign-in**: a session host FreeRDP hasn't seen makes it ask
  "Do you trust the above certificate? (Y/T/N)" on stdin; from a desktop shortcut there is no terminal,
  so it aborts (`certificate not trusted`, `ERRCONNECT_TLS_CONNECT_FAILED`). Shortcut output goes to the
  journal (`journalctl --user | grep DING`). `nautilus-connect` passes `/cert:tofu`, which stores a new
  host's certificate on first use but still refuses a changed one. 3.34.2 labels a *new* certificate
  "REMOTE HOST IDENTIFICATION HAS CHANGED" (it prints the warning in the first-use path too).
- **Dock icon / pinning**: FreeRDP's window class is `xfreerdp` unless `/wm-class` is given, so GNOME
  couldn't match the session to a menu entry (generic icon, no Pin to Dash). `nautilus-connect` passes
  `/wm-class:nautilus-<rdp base name, lower case, spaces to ->` and `nautilus-add-connection` writes the
  same id as the entry's file name and `StartupWMClass`; keep the two id rules in step. The icon is the
  user's own `~/.local/share/icons/nautilus-nvd.svg|png` if present (never commit a Microsoft logo to
  the repo), else `preferences-desktop-remote-desktop`.
- 3.34.2 prints a garbled fallback "Browse to:" URL (`%3A`/`%2F` treated as printf conversions, and
  commercial `login.microsoftonline.com`) when the AAD helper is interrupted. Cosmetic for us; the
  helper path is unaffected.

## Pitfalls already hit (don't repeat them)
- **Wrong DoD bundle**: DISA also publishes a **WCF** bundle ("WCF B&I PKI"), which contains DoD's
  web-content-filter (TLS inspection) CAs. Don't install it; it doesn't help and lets those proxy CAs
  vouch for any website. Use "DoD PKI Only".
- **Flathub FreeRDP (`com.freerdp.FreeRDP`) doesn't work for CAC sign-in** (checked with 3.33.0):
  - its sign-in window (`freerdp-qt-aad-helper`) has no client-certificate support, so Entra shows
    **"Certificate validation failed"** without ever offering the CAC;
  - it's built with `WITH_XDG_AAD_AUTH_HELPER=OFF`, and the xdg helper can't work across the sandbox anyway;
  - its bundled `/app/lib/pkcs11/opensc-pkcs11.so` was a broken symlink.
  Don't spend time on p11-kit forwarding or `flatpak override` workarounds. Build natively instead.
- **`.rdpw` files**: FreeRDP decides whether an argument is a connection file by its extension, so
  rename (or copy) them to `.rdp`.
- **Wrong cloud**: if the log shows `login.microsoftonline.com`, the Government `/azure:` options are missing.
- **The CAC prompt only appears after entering the username** on the Microsoft page.
- **Blank Qt sign-in window** (`dma_buf acquisition failure`) only affected the Flatpak's Qt helper;
  it doesn't apply to the xdg/Chrome helper.

