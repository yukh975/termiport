# Changelog

All notable changes to TermiPort, newest first. Format based on
[Keep a Changelog](https://keepachangelog.com/); versions are
`YY.M.D.N`.

🇷🇺 [Версия на русском](CHANGELOG.ru.md) · [简体中文](CHANGELOG.zh.md)

## 26.12.28.137

- On macOS, holding ⌘Q or ⌘W now waits for you to release Q or W before quitting or closing the current tab. This prevents a held shortcut from closing another window or app.
- Local Terminal no longer connects to the TermiPort agent by default. This prevents SSH from trying vault keys before asking for a password. To use those keys again, enable **Settings → Agent → Set SSH_AUTH_SOCK in local tabs** and open a new tab.
- On a first SSH or SFTP connection, verify the server fingerprint and select **Use the saved password** to sign in without retyping the password from the host editor. This option is unavailable if the server key changes.

## 26.12.27.136

- Home now shows Recent connections below Favourites, including saved serial devices where supported. Settings → General lets you change the default of five profiles or turn history off.

## 26.12.27.135

- In SSH tools, search Linux processes, inspect systemd services and their journals, and confirm service actions. Manage tunnels across tabs in one window.
- Compare two remote UTF-8 files over SFTP. Edit configurations and scripts with syntax highlighting, a private backup and a conflict check before replacement.
- On Android, the active search field in SSH tools stays above the keyboard when you rotate the screen.

## 26.12.26.134

- Arrange up to four terminals in a workspace, drag the dividers to resize them and save the layout on this device.
- Send a line to selected SSH sessions after reviewing the recipients. Search terminal output and save encrypted snapshots locally.
- Fixed the Ctrl+Shift+L vault lock shortcut on Windows.
- Manage SFTP transfers in Queue. Pause a copy, cancel an individual job or resume an interrupted file after reconnecting to the same host without quitting TermiPort.
- Compare files byte by byte or sync folders in one direction. Review changes, skip conflicts, keep both versions or replace selected files. Sync never deletes destination-only files.
- Open an RDP or VNC session full screen on a local display of your choice. View all remote displays together or focus on one. On compatible RDP servers, you can request two side-by-side displays.
- Send and receive files through a temporary RDP drive. On desktop computers you can also share a folder or drive with read-only access. Sharing ends with the session.
- Play sound from Windows or xrdp on your device. Audio starts muted and stops when you switch tabs.

## 26.12.25.133

- On macOS, hold ⌘Q for one second to quit or ⌘W to close the current tab. In Settings → General, choose hold, confirmation or immediate action for each shortcut.
- Before installing an update on macOS, Windows or Android, TermiPort asks you to confirm that all sessions will close. Cancel is selected by default.
- Import SSH connections from mRemoteNG XML and SFTP sites from WinSCP INI. On Windows, import saved PuTTY and KiTTY sessions directly from the registry.

## 26.12.24.132

- About TermiPort now links to the privacy policy and instructions for deleting a sync account.
- Android now asks about notifications before opening the first session. Lock and Disconnect all in the session notification now reach the app.
- Unlocking an active Android session no longer shows a warning that Android closed it.
- Returning to an open terminal after switching apps no longer repeats the session history.

## 26.12.21.131

- Added space between the star and Favourites on the Home screen, in the Favourites heading and in profile forms.
- Password options now opens the selected RDP or VNC profile from Favourites without connecting. Opening a mobile menu by touch no longer highlights Connect or the first item. Keyboard focus stays visible.
- On Android, the Back button or gesture closes the top menu first. If Back would minimize TermiPort, the app asks for confirmation. Cancel or press Back again to stay in the app.
- On Android, iPhone and iPad, tap once to open folders in SSH Hosts, RDP/VNC and both SFTP panes. Tapping the three dots opens only the menu.

## 26.12.21.130

- The entire menu now scrolls together on Android, iPhone and iPad. Menu items stay clear of the system bars, and Android icons follow the app’s light or dark theme.
- Open Sync directly from the mobile menu. Back returns to the previous screen without the initial green outline. Removed the duplicate entry from Settings and fixed the clipped Done button in landscape.
- Mobile keyboards no longer automatically capitalize or correct usernames, hostnames or connection labels. You can still enter uppercase letters manually.

## 26.12.21.129

- The General menu groups Home and Favourites on desktop and mobile. Open Favourites to see saved connections or learn how to add the first one. Removed the duplicate New Host action from the mobile menu.
- Right-click a saved SSH, RDP or VNC profile or tap ⋯ on mobile to add it to Favourites or remove it without editing the profile.
- Favourites now offers the same profile actions as Hosts and RDP/VNC. Right-click a profile or tap ⋯ to edit, duplicate or delete it. Remove from Favourites keeps the saved profile.
- In RDP and VNC, use Ctrl+C, Ctrl+X and Ctrl+V to copy, cut and paste text. Command shortcuts work on Mac and iPad. On a touchscreen, hold Keyboard for these actions.

## 26.12.19.128

- Organize SSH, RDP and VNC profiles with tags, colors, notes and favorites. Select multiple tags to find profiles that share all of them.
- Home now shows favorites and recent connections. Quick search finds hosts, keys and snippets. Selecting a snippet opens it for review.
- Teams now explains when access has been revoked. Schedule history shows connection errors. On mobile, Import is under SSH.
- Fixed an Android shutdown issue and improved how search handles the keyboard, screen rotation and notification permissions on mobile.

## 26.12.15.127

- SSH, SFTP and RDP/VNC lists no longer select the first row when you open a folder or return from a session. Click empty space to clear the selection. A single search result is still selected automatically.

## 26.12.15.126

- RDP now negotiates NLA or TLS automatically. Fixed disconnects on xrdp cursor updates. Closing the last SSH, RDP or VNC tab or a failed connection restores the original folder and search.

## 26.12.15.125

- RDP profiles can use TLS without NLA for xrdp servers. NLA remains the default.
- Fixed distorted or missing graphics on xrdp servers, including ALT Linux.

## 26.12.15.124

- Closing the last session tab now returns you to **Home** instead of **SSH Hosts**.

## 26.12.14.123

- The new **Home** page explains each menu section before you choose one.
- The sidebar now groups Hosts, SFTP, Keys, Known Hosts and Teams under **SSH**. **Terminal** is now **Local Terminal**.
- **Monitoring** can check the TCP port of a saved RDP or VNC profile without signing in.

## 26.12.14.122

- The connection lists are now called **SSH/SFTP** and **RDP/VNC**. RDP and VNC profiles share their own nested folders. Search by name, connect with Enter or a double-click, and use the context menu to edit or duplicate a profile. Disconnect closes the tab.
- Open **Monitoring** from the sidebar to see all monitored hosts, ports and check results. Use the SSH folder tree or search to add or remove a check without changing the saved host.

## 26.12.12.121

- The official server now offers temporary free access to unlimited synced devices, organization creation, Teams and Enterprise. Server administrators can restore license limits manually.

- Teams can search across folders. Organization owners and admins can filter members and download matching activity as JSONL.
- Hosts → Monitoring checks selected SSH ports, keeps a local history and alerts you when a port becomes unavailable or recovers.
- Schedule saved SSH snippets on this device, approve the command and hosts, and review exit codes in Schedules.
- RDP connects faster to Windows with a local account.
- After an RDP or VNC session ends, choose Reconnect or Close. Manage saved passwords from the profile.
- On Linux, the application menu now lists TermiPort under Internet.

## 26.12.11.120

- RDP uses the Windows keyboard layout when you type on a physical keyboard. Switch layouts using the shortcut configured in Windows or the language indicator on the remote taskbar.
- Copy and paste text between your device and Windows when the server allows clipboard sharing. On a Mac, use ⌘C and ⌘V.
- The RDP pointer follows your mouse during screen updates. The remote desktop no longer draws a second pointer.
- With **Auto resolution** enabled, RDP requests the window size at sign-in and when the window changes on compatible servers. **Fit to window** scales an RDP or VNC desktop to fill the tab.
- In RDP and VNC, **Disconnect** closes the tab. If the connection drops, the tab offers **Reconnect**. In 1:1 view, drag with the mouse or swipe with **Pan** enabled.
- RDP and VNC profiles can save a password in the encrypted vault. Opening the profile or selecting **Reconnect** signs in with the saved password. Use **Password options** to replace or forget it.
- For an RDP server with an untrusted certificate, compare its SHA-256 fingerprint and choose whether to trust it once or remember it for that address and port. If a remembered certificate changes, the connection pauses for confirmation.
- In RDP and VNC tabs on Android, each tap on Backspace in Gboard now sends one deletion, including when you alternate Enter and Backspace or tap several times in quick succession.

## 26.12.11.119

- Save personal RDP and VNC profiles in Remote Desktops. Profiles sync between devices and are included in encrypted backups. Open a profile in a tab to view and control the remote desktop. Switch between fit and actual size, and use the Keyboard button on mobile.

- On Linux, update TermiPort through your package manager or replace the AppImage with the latest download. The app now shows “Check for Updates” only in builds that receive in-app updates.

## 26.12.9.118

- The gateway recording viewer now closes when the app goes into the background or the retention period ends. A delayed response cannot reopen the recording.
- Android handles closing the app without a crash when the USB receiver is already unregistered.
- Locking the vault invalidates a pending team key selection, even if you unlock it before returning from the file picker.
- Self-hosted SQLite restore checks archive integrity, database schema and key compatibility with existing SSH gateway data before stopping the server.
- Enterprise checks the validity window reported by the OIDC provider before and after fetching group membership.

## 26.12.9.117

- Enterprise owners can require approval for each SSH certificate on a specific host. An approval is valid for one issuance on the requesting device.
- Enterprise owners can see active SSH gateway sessions and disconnect them. When recording is enabled, members see the retention period before connecting. Owners can review or delete recorded terminal output.
- Self-hosted Enterprise deployments can check membership against LDAP or Active Directory and use OpenID Connect for portal sign-in.
- The documentation now includes a FAQ and practical examples for setup, troubleshooting and team access.

## 26.12.8.116

- Enterprise owners can grant SSH access to a specific host and login. The app requests a certificate valid for up to five minutes. The portal records issuance and revocation.
- Managed Linux hosts can now fetch signed revocation lists automatically. After an update, OpenSSH rejects revoked certificates on new connections. Existing sessions stay open.

## 26.12.8.115

- Organization owners can require two-factor authentication. Owners and administrators can set member access deadlines and review recent changes without seeing vault contents.

## 26.12.8.114

- New software SSH keys default to ML-DSA-44 + Ed25519. Ed25519, ECDSA P-256 and RSA 4096 remain available. Search keys by label, fingerprint, algorithm or device and press Esc to clear the filter.
- Added a link to Currency Converter on F-Droid under About TermiPort → Our projects.

## 26.12.7.113

- The “Our projects” section in About TermiPort links to Twinbox, 3X-UI Manager, the 3X-UI manual and netadm.pro.
- Teams owners and administrators can share a password or SSH private key with the people who have access to a host. After revoking access, replace the credential on the SSH server too.
- Open Session Information to check the negotiated key exchange for each SSH hop. Sync now prefers hybrid TLS when the server supports it.
- Shared Teams credentials now use X-Wing. Existing credentials migrate after their recipients open the updated client and an administrator refreshes the workspace.

## 26.12.6.112

### Fixed

- Android and desktop now check for updates before vault unlock. You can install a fix even if the vault fails to open. On iPhone and iPad, the lock screen links to the latest IPA and installation instructions.

## 26.12.6.111

### Fixed

- Fixed a vault opening error after syncing a deleted record that an older client did not recognize. The app now restores the local deletion flag from the verified encrypted record without resetting the vault.

## 26.12.5.110

### Added

- Teams — Share SSH hosts and snippets with members of a licensed Team or Enterprise organization. Each member connects with their own key or password.
- The portal now supports organization invitations with a role. Invitations can be accepted, declined or revoked.
- The website and portal now support Simplified Chinese. A private feedback form is available on the website.

## 26.12.5.109

### Added

- The built-in TermiPort account portal shows devices, security settings, licenses and browser sessions. Sign in with a one-time code from the app. Review email and password changes, devices, authenticator settings and security keys on the originating device.
- Server administrators can review accounts and end portal sessions. A signed Team or Enterprise license lets owners create organizations and assign paid seats and roles. Shared vaults and collaborative command execution are not available yet.
- Snippets can remember selected SSH hosts. Saved hosts are listed first and
  preselected for the next run. You can change the selection for a single run.

### Fixed

- The confirmation for deleting a snippet appears above its editor.

## 26.12.4.108

### Added

- The build for iPhone and iPad running iOS or iPadOS 16 or later is for testing and may be unstable. Sign the IPA with AltStore Classic or Sideloadly. The terminal includes a row of extra keys, and SFTP can use a folder selected in Files.
- Save frequently used commands as snippets and run them on selected SSH hosts.
  Each host opens a separate tab with its output. Snippets sync with the vault and
  are included in encrypted backups.
- Android can upload and download SFTP files in a folder chosen through the system
  picker. The picker also lets TermiPort open imports, keys, backups, and settings.
- Android supports USB serial adapters and can share serial logs through the system
  share sheet.
- An optional Security setting opens the encrypted vault on this device without a
  password or key prompt. The setting is off by default.
- The website has a release history in English and Russian.

### Fixed

- Changing the terminal font size keeps Settings headings at their usual size.

## 26.12.2.107

### Added

- Android terminals have a compact Esc, Tab, Ctrl, Alt and arrow-key bar alongside
  the system keyboard. Keys preserve IME focus and work while the keyboard is hidden.

### Fixed

- Password visibility buttons now cover SSH and keyboard-interactive prompts,
  key passphrases, PINs, host defaults, backup passwords and security setup forms.
  Revealing a secret preserves its value; disabled fields hide it again.

## 26.11.30.106

### Fixed

- Android terminal history scrolls with finger swipes while the system keyboard
  is open or hidden. Only taps open the keyboard; swipes do not send shell keys.

## 26.11.30.105

### Changed

- Android now uses the system keyboard in terminals and forms instead of the
  built-in letter pad. Terminal text goes through the native IME bridge; the
  terminal reserves space for the keyboard.

## 26.11.30.104

### Improved

- Terminal selections remain clearly visible when focused or unfocused. Homebrew
  uses lighter blues, and terminal text automatically meets a minimum contrast
  ratio of 4.5 while retaining colors.

## 26.11.29.103

### Fixed

- Android: commands in the phone menu, including New Host, now run only after
  the menu has closed, so an open drawer can no longer reject them.
- Port forwarding: a tunnel tab has a Disconnect button, and the tab menu has a
  Disconnect item. Both end the SSH session without closing the tab; Reconnect
  starts the forward rules that were running again.

## 26.11.27.102

### Added

- SSH Client settings for connection, handshake, request and SFTP timeouts, and
  global `ServerAliveInterval` and `ServerAliveCountMax` settings.

### Fixed

- Terminals send Tab and Shift+Tab even when the webview omits the legacy key code.

## 26.11.22.101

### Fixed

- The mouse wheel scrolls terminal output history when available. With no
  scrollback, it no longer sends up and down arrow keys to the shell.

## 26.11.22.100

### Fixed

- Android: New Host and other commands from the phone menu now run when tapped.
  Menu rows keep their height when the action list scrolls.

## 26.11.20.99

### Fixed

- Settings ▸ Keyboard: the shortcut list scrollbar now sits at the dialog edge,
  clear of the Reset buttons, as in the other Settings tabs. The pane had its
  own scroll container with a 6 px inset, so it bypassed the shared right gutter.

## 26.11.20.98

### Changed

- Reverted the Material 3 redesign that shipped in 26.11.19.96. Every platform
  is back on the compact native layout of 26.11.18.94: 13 px system text,
  26 px fields, 6 px radii, and colours taken from the terminal theme.
- Phone: the slide-out drawer, the top tab strip and the compact lists are
  back. The overflow menu and the four-tab bottom navigation are removed.
- Removed the Material Symbols icon set (`M3Icon.svelte`, `m3icons.ts`); the
  app uses the same text glyphs and small icons as 26.11.18.94.

### Fixed

- Android no longer uses the Material 3 palette, 56 px list rows, pill buttons
  or full-screen Material dialogs and settings sheets.

## 26.11.20.97

### Changed

- Desktop: the compact native layout is back. Windows and dialogs keep the
  13 px system font, 26 px inputs, 6 px radii and small round-cornered list
  icons, and the chrome again follows the terminal theme's colours instead of
  the Material palette. Material 3 stays on phones, where it was introduced.

### Fixed

- Desktop: sidebar labels no longer truncate (Known Hosts), list rows are
  compact again, and dialogs, Settings, the lock screen, the file table and
  the terminal overlays no longer look like a tablet app.

## 26.11.19.96

### Changed

- Material 3 design across the app: colour roles, surfaces, typography,
  dialogs, list rows and icon buttons, in light and dark themes.
- Phone: the slide-out drawer is replaced by an overflow menu and a four-tab
  bottom navigation (Hosts, Terminal, Keys, SFTP). Menu actions are grouped
  and the menu scrolls inside the safe area, so the items below Known Hosts
  stay reachable.
- Material Symbols icons replace text glyphs on toolbars and dialogs; phone
  touch targets are at least 48 px.
- Settings on phones is a section list with a back button and a pinned Done
  button.

### Fixed

- Phone: pages, dialogs, sheets and the extra-key row no longer draw under the
  Android status bar, navigation bar or the bottom navigation.
- Phone: the host, group and serial editors open as a full-screen sheet and
  clear the system bars instead of showing a narrow side panel.
- Phone: the SFTP file table hides permissions and modification time before
  its columns can overflow a 360 px screen.

## 26.11.19.95

### Fixed

- Phone: the Settings ▸ Sync account buttons (Sign Out, Delete Account, Done)
  no longer overlap on narrow screens. They keep their natural width and wrap
  onto extra lines instead of being squeezed into equal thirds.
- Phone: opening the menu no longer draws a focus outline around the top
  Terminal item; the drawer focuses its container, so Terminal looks like the
  other menu items.
- Settings: the dialog is wider on desktop, and the scrollbar is pinned to the
  right edge with a gutter so it no longer sits on top of the buttons.

### Changed

- Phone: shorter button labels where the heading already gives context — Add
  instead of Add Security Key… and Add Backup Key…, Sign Out instead of Sign
  Out on This Device. Screen-reader names stay fully descriptive.

## 26.11.18.94

### Fixed

- Settings ▸ Sync: the Done button no longer floats over the pane's buttons.
  On desktop it sits on the account row next to Delete Account, right-aligned;
  on narrow phone screens it wraps to the right edge without overlapping
  anything. Other Settings sections keep Done at the bottom right.

## 26.11.17.93

### Fixed

- Phone: Keys rows are readable again — the label and fingerprint no longer
  collapse into a one-character column next to the action buttons. On phone
  the row actions (Copy Public Key, Copy Private Key, Show/Restore) are
  icon-only buttons below the key info; desktop keeps the text buttons.

## 26.11.17.92

### Changed

- Linux: the desktop package is now `termiport` instead of `termi-port`; the
  sync server package remains `termiport-server`. The new package declares the
  old name so installing it replaces `termi-port`, and the displayed name
  stays TermiPort.

### Added

- Keys: Copy Private Key (button and context menu) for file keys. The OpenSSH
  private key is copied as stored, so a key with a passphrase stays encrypted.
  Secure Enclave and security keys have no exportable private key.

## 26.11.12.91

### Fixed

- Windows: Check for Updates no longer flashes a console window. The delayed
  silent NSIS launch uses `wscript` + VBScript (`Run …, 0`) instead of
  `powershell.exe` or `.cmd`/`ping` (both could still show a console on some
  Windows builds).

## 26.11.12.90

### Fixed

- Android: ExtraKeys no longer covers About TermiPort in the side menu (hidden
  while the drawer / tab switcher / action sheet is open).
- Android: outside the terminal, ExtraKeys opens by tapping an input field (no
  floating KB icon). The KB toggle remains only over a live terminal session.

## 26.11.12.88

### Fixed

- Windows: Check for Updates no longer flashes a console window with
  `ping 127.0.0.1` while waiting to replace the running exe — delay runs in a
  hidden PowerShell process instead.
- Android ExtraKeys: Enter is on the letter pad (right of M), not a second
  Backspace; Backspace stays next to Space. Dropped Enter and duplicated
  `|` `/` `-` `~` `` ` `` from the top mods row (symbols live on the 123 layer).
  Collapsed bar shows only the KB button; Esc/Ctrl/arrows appear with the pad.
- Android TopBar: Hosts / session title vertically centers with the hamburger.
- Android ExtraKeys: layout switch (EN/RU) only for languages enabled on the
  phone’s keyboards (IME subtypes ∩ built-in pads); EN always available.
- Android: one ExtraKeys keyboard everywhere (terminal, Settings, Lock, forms);
  system soft keyboard is not used (`adjustNothing`, `inputmode=none`).

## 26.11.12.87

### Changed

- Android: ExtraKeys is now a built-in on-screen keyboard (English QWERTY by
  default, plus a 123 layer). The KB button toggles the letter pad; sticky
  Ctrl/Alt apply to the next pad key. System IME / Gboard is no longer opened
  for the terminal (layout import from the phone comes later).

## 26.11.11.86

### Fixed

- Android ExtraKeys: sticky Ctrl then a Gboard letter no longer types a plain
  character. `finishComposingText` no longer clears the composing buffer before
  `commitText` (that re-emitted the letter after sticky was consumed); ExtraKeys
  blurs the WebView and re-focuses the native IME host after each bar tap.

## 26.11.11.85

### Fixed

- SSH: old appliances (Cisco IOS and similar) no longer drop during key
  exchange — DH GEX uses OpenSSH-like 2048/4096/8192 group sizes, and fixed
  `diffie-hellman-group14-sha1` / `group1-sha1` are preferred ahead of GEX.
- SSH: RSA keys authenticate with legacy `ssh-rsa` when the server has no
  `server-sig-algs` extension or only advertises `ssh-rsa`. Host-key order
  also offers `ssh-dss` last; pinned RSA known-hosts prefer `ssh-rsa` after
  `rsa-sha2-*`.
- Android ExtraKeys: sticky Ctrl/Alt map ЙЦУКЕН letters to QWERTY (Ctrl then
  Cyrillic «с» → ^C). A single DEL that Samsung sends when clearing composing
  after that letter is ignored so the interrupt is not followed by backspace.
- Android ExtraKeys: sticky Ctrl then a letter from Gboard no longer types a
  plain character. Soft input stays on the native IME view (xterm stdin off;
  no `term.focus()` on Android), `onData` still runs through the sticky map,
  and IME text is delivered once (not plugin event + `evaluateJavascript`).
- Android: ExtraKeys only show over a live connected terminal (not Hosts /
  ended sessions) and hide under Settings/drawer; bar z-index stays below
  modals so Settings is not covered.
- Android PhoneDrawer: Sync/Settings stay above the system navigation bar
  (pinned footer + `--android-inset-bottom`, same pattern as 3X-UI-Manager /
  currency-bot); swipe left closes the drawer. Native bottom inset falls
  back to `navigation_bar_height` when WindowInsets report 0.

### Changed

- SSH: after modern algorithms, the client offers the full legacy set russh
  still implements (NIST ECDH, SHA-1 KEX, CBC/3DES, HMAC-SHA1, `ssh-rsa` /
  `ssh-dss`) so older network gear can connect without a special profile.

## 26.11.11.84

### Added

- Hosts: right-click **Connect via Jump Host…** opens a searchable picker and
  connects once through that jump host without changing the host’s saved jump
  settings. Reconnect in the tab keeps the same override.
- Host and group editors: adding a jump host uses a searchable host picker
  instead of a plain drop-down.

### Fixed

- Android ExtraKeys: sticky Ctrl/Alt again apply to the next soft-keyboard
  character (Ctrl then c → ^C). Modifier state lives in a shared module so the
  IME path does not depend on the ExtraKeys component instance.

### Changed

- Android ExtraKeys: Enter is pinned on the right (like the keyboard icon on the
  left); Esc/Ctrl/… scroll between them.

## 26.11.11.83

### Fixed

- Android ExtraKeys: sit above the system navigation / gesture bar (not only
  above Gboard). The keyboard icon is pinned first on the left and does not
  scroll with the other keys.
- Android foldables (Huawei Mate unfolded): TopBar and the hamburger menu stay
  below the status bar. Insets are re-read from the decor root (plus cutout /
  status_bar_height) on configuration change; the WebView’s consumed inset was
  reporting top=0 after unfold, so ||| sat under the clock and could not be tapped.

## 26.11.11.82

### Changed

- Android ExtraKeys: larger keys in one horizontally scrolling row (no More/Back).
  The soft-keyboard control is a keyboard icon instead of the “KB” label.

### Fixed

- Android: ExtraKeys sit in a fixed bar above Gboard (`bottom: --android-ime` from
  WindowInsets + visualViewport + a JS bridge). Esc/Ctrl/Tab no longer open the
  soft keyboard (only the keyboard icon does); after a bar tap the IME is
  re-attached without `showSoftInput`, so sticky Ctrl then a letter (Ctrl+C) works
  and the bar stays visible.
- Android foldables (Huawei Mate and similar): keep the phone chrome after unfold
  and pad the top with the native status-bar inset. Unfolding past 600 CSS px used
  to switch to the desktop tab bar with `env(safe-area-inset-top)` still 0, so the
  menu sat under the notification shade and clock.

## 26.11.11.81

### Changed

- Android ExtraKeys: larger keys, horizontal scroll, keyboard icon (superseded by
  the 26.11.11.82 ExtraKeys layout/IME fixes).

## 26.11.10.80

### Fixed

- Lock screen: the Touch ID / fingerprint sheet opens on its own. The automatic
  call was skipped because `autoBioAt` and `epoch` both started at 0, so the
  effect bailed out forever when the lock screen mounted already locked (the
  Unlock button bypasses that path). The desktop and Android webviews also keep
  reporting the page as hidden while the window is on screen; a system cancel
  before the sheet can appear is retried instead of being counted as the user
  dismissing it.
- Session ended bar: Enter reconnects and Escape closes the tab. Close was the
  first focused button after a clean or coded exit, so Enter closed the tab;
  Reconnect is focused first, and the keys are bound explicitly. Auto-reconnect
  still follows the host’s Reconnect pause after a drop or a peer close.
- Android: ExtraKeys move above the soft keyboard instead of sitting under it.
  The app listens for IME window insets and pads the phone layout so Esc/Ctrl/Tab
  stay tappable while Gboard is open.
- Lock screen: Touch ID / fingerprint auto-prompt runs only when the app opens
  already locked. After you unlock once, Lock (or idle lock) shows the button
  without raising the system sheet, so locking does not immediately undo itself.
- Lock screen: the password fallback link says “Unlock with password” instead of
  “Sign in with password”.

## 26.11.10.79

### Fixed

- Lock screen: Touch ID / fingerprint auto-prompt no longer depends on Tauri
  window focus (isFocused() often stayed false at startup and cancelled the
  timer). It opens on its own with a short retry/backoff.
- Android: ExtraKeys (Esc, Tab, Ctrl, arrows) work again while Gboard is open.
  The native IME overlay was full-screen and disabled WebView focus, so the bar
  never received taps. It is a 1×1 view again; sticky Ctrl also applies to the
  next soft-keyboard character (Ctrl then c → ^C).

## 26.11.9.78

### Fixed

- macOS: Touch ID on the lock screen actually shows again. The system sheet
  needs a focused window; auto-prompt waits for focus and a short delay, and
  dismissing the sheet no longer flips straight to the password form. The
  automatic update dialog no longer opens over the lock screen (it was
  cancelling LocalAuthentication). Check for Updates… still works while locked.
- Android: fingerprint unlock auto-prompts on the lock screen (longer settle for
  BiometricPrompt; failed first attempts retry instead of sticking on password).
- Android: soft keyboard opens only from the ExtraKeys KB button — terminal taps
  no longer raise Gboard, so the session can scroll normally.
- Android: terminal cursor stays visible (canvas renderer; inactive caret matches
  the chosen style when focus is on the native IME view).

## 26.11.9.77

### Changed

- Lock screen: with fingerprint / Touch ID / Windows Hello unlock enabled, the
  biometric prompt opens on the lock screen. Sign in with password and unlock
  with security key remain available.

### Added

- GitLab release: `termiport-license` builds for Windows (`-windows-x64.exe`) and
  Linux (`-linux-x64`) next to the existing macOS tools. Not published to GitHub.

## 26.11.9.76

### Fixed

- Windows: Check for Updates no longer dies with “Windows cannot find \\”. The
  updater used `cmd start` with a quoted title; escaped quotes collapsed to
  `\\`, so the delay script never ran. It now runs the script directly as a
  detached `cmd /C` process.
- Updates: the automatic “update available” prompt also appears on the lock
  screen — checking does not need the vault unlocked.

## 26.11.9.75

### Fixed

- Android: terminal typing actually reaches the session. Tauri on Android never
  delivers `InvokeBody::Raw`, so every `session_write` failed with "expected raw
  bytes"; keystrokes now go through `session_write_b64`. Local shell starts as
  `sh -i` so the prompt and echo show up.
- Tests: `no_common_kex_is_readable` no longer uses `diffie-hellman-group1-sha1`
  (the client still offers it for Cisco); the fixture server offers `none`.

## 26.11.9.74

### Fixed

- Android: the terminal IME overlay no longer steals focus on every tap (that
  opened the keyboard everywhere and swallowed input). Focus only when the
  terminal asks for the keyboard.

## 26.11.9.73

### Fixed

- Android (Samsung): accept soft-keyboard input via `sendKeyEvent` /
  `setComposingText` as well as `commitText` — Samsung Keyboard on S23 was
  opening Gboard but never delivering characters.

## 26.11.9.72

### Fixed

- Android: Termux-style full-screen InputConnection for terminal typing (replaces
  the tiny EditText), plus a KB key on the extra-keys bar to reopen Gboard.

## 26.11.9.71

### Added

- Drag to reorder session tabs (desktop tab bar and phone tab sheet).

## 26.11.9.70

### Fixed

- Android: terminal typing through a real native `EditText` InputConnection
  (WebView focus disabled while the keyboard is open; text injected into the
  page). Phone dialog actions (Later/Install) and Reconnect/Close share equal
  button widths.

## 26.11.9.69

### Fixed

- Android: soft keyboard via a native `InputConnection` view (Termux/Termius
  style: `VISIBLE_PASSWORD|NO_SUGGESTIONS`). WebView/xterm overlays never got
  reliable Gboard input — tap the terminal to type.

## 26.11.9.68

### Fixed

- Android: soft keyboard typing again. Drop the ExtraKeys text field (Gboard
  never reliably fed it); restore the near-invisible terminal IME overlay with
  `beforeinput` / value flush — the WebView stand-in for Termius/Termux’s
  native InputConnection path.

## 26.11.9.67

### Fixed

- Android: Install again opens the system package installer. `.64` dropped
  `REQUEST_INSTALL_PACKAGES` / PackageInstaller to quiet Play Protect, which
  made the Install button do nothing — restore that path (Play Protect may warn
  once on sideloaded builds).

## 26.11.9.66

### Fixed

- SSH: offer legacy key exchange, CBC ciphers, HMAC-SHA1, and plain `ssh-rsa`
  (last) so older Cisco IOS appliances can connect.

## 26.11.9.65

### Fixed

- Android: type into a real text field above ExtraKeys. xterm's helper cannot
  host Gboard/Samsung Keyboard; ExtraKeys no longer steal focus into that helper.

## 26.11.9.64

### Fixed

- Android: drop `REQUEST_INSTALL_PACKAGES` so Play Protect stops flagging the
  sideloaded APK; updates open through the system installer UI.
- Android: soft keyboard / paste — treat the helper as a real visible field
  (opacity 1), and forward paste / `insertFromPaste` into the session.

## 26.11.9.63

### Fixed

- Phone: the menu opens while the vault is locked and offers Check for Updates and About.

## 26.11.9.62

### Fixed

- Android: soft keyboard and terminal cursor. Focus stays on xterm’s helper
  textarea (full-size, slightly visible so Gboard attaches); the previous
  overlay stole focus and hid the cursor. Activity uses `adjustResize`.

## 26.11.9.61

### Added

- Hosts search: clear with the X control or Escape.

### Fixed

- Android: soft keyboard (Gboard and others) types into the SSH terminal again.
  Input no longer depends on xterm’s helper field or `isComposing`, and Android
  is detected from the WebView user agent before env info returns.

## 26.11.8.60

### Changed

- Windows installer: when TermiPort is already installed, the selected choice is
  to install over it and keep settings. Uninstall stays on that page.

### Fixed

- Windows: Check for Updates starts the installer.

## 26.11.7.59

### Added

- Vault and sync password fields have an eye. It shows the master password on
  the lock screen, when creating it, and when changing it, and the sync
  password when signing in, creating an account, confirming it, or changing it.

### Fixed

- Windows and Linux: the Hosts tab starts at the left. The gap for the macOS
  window buttons stays on macOS only.

## 26.11.6.58

### Added

- Linux desktop packages. A `.deb` built on Ubuntu 22.04 installs on Ubuntu
  22.04 and 24.04 and on Debian 12 and 13. ALT p11 and Sisyphus get an `.rpm`.
  An AppImage covers other distributions that have WebKitGTK 4.1.
- Linux: **Check for Updates…** installs that package. On Debian, Ubuntu, and
  ALT it asks through PolicyKit. An AppImage replaces its own file and opens
  again.

## 26.11.6.57

### Added

- Windows: **Check for Updates…** downloads the installer and installs it.
  The installer closes TermiPort and opens it again. Authenticode signing runs
  when a code-signing certificate is configured for the build.

## 26.11.5.56

### Fixed

- Windows: the app no longer quits at launch and leaves an empty window. The
  built-in agent opens its named pipe on the async runtime, the same way the
  Mac app opens its socket.
- Windows: the local SFTP pane opens the user profile. A drive path such as
  `C:\Users\yukh` is no longer rewritten with a leading slash, which made
  Windows reject the folder.

## 26.10.30.55

### Fixed

- Android soft keyboard: stop xterm from swallowing IME input after keyCode 229
  (`_keyDownSeen`), and forward typed text from both the helper textarea and the
  IME overlay so characters reach the SSH session.

## 26.10.30.54

### Fixed

- Android soft keyboard: use a dedicated near-invisible IME overlay and lift
  xterm’s helper textarea above opacity 0, so Chromium/Gboard actually attaches
  and typed characters reach the SSH session.

## 26.10.30.53

### Fixed

- Android soft-keyboard input in SSH sessions: detect Android at keystroke time
  (not only at tab mount), accept plain `input` events from WebView, and fall
  back when IME only fills the helper textarea after keyCode 229.

## 26.10.30.52

### Fixed

- On Android, soft-keyboard typing in an SSH session reaches the terminal again
  (xterm was swallowing IME `input` events after keyCode 229).

### Changed

- Phone Hosts: search is a full-width row; + Host / + Group sit under it; Import
  moves into the single side menu (hamburger), which also replaces the separate
  ⋮ overflow menu.

## 26.10.30.51

### Fixed

- Selected hosts in the hosts list show a clear highlight and a left accent bar,
  so multi-select is visible without relying on the detail pane or toolbar.

## 26.10.30.50

### Added

- Select several hosts in the hosts list (⌘/Ctrl-click, Shift-click, or Select All
  after a search) and open them all in separate tabs with Enter, Connect, or the
  context menu.

## 26.10.30.49

### Fixed

- Android fingerprint unlock no longer freezes on “Unlock with Fingerprint”
  (BiometricPrompt resolves asynchronously instead of blocking the plugin thread).

### Changed

- On phone-sized screens, Settings is a section list with Back into each pane
  instead of a wrap of tiny tabs; buttons and links use larger tap targets.

## 26.10.30.48

### Fixed

- Android release builds bake in the update server address, so Check for Updates
  and in-app APK install work (26.10.29.47 omitted it and always reported that
  the build does not receive updates).

## 26.10.29.47

### Added

- Android can check for updates and install a signed APK through PackageInstaller
  (after allowing installs from TermiPort). The update target is `android-aarch64`.
- Android keeps SSH and local sessions alive when the app is backgrounded
  (foreground service, detach/reattach, and a Reopen notice after process death).
- Android vault unlock with fingerprint on API 31+ (Android Keystore ECDH, same
  BioSlot path as Touch ID on Mac).

### Fixed

- Android native plugins no longer overwrite each other under one Tauri plugin id.

## 26.10.29.46

### Fixed

- Android sync HTTPS uses Mozilla CA roots instead of the platform TrustManager,
  so Let's Encrypt certificates are not falsely treated as revoked and sign-in
  can reach the second factor.

## 26.10.29.45

### Fixed

- Android release builds keep the rustls platform verifier: R8 no longer
  strips it, so sync can reach the server after the password step and
  continue to the second factor.

## 26.10.29.44

### Fixed

- Settings and other dialogs fill the phone screen: section tabs wrap, the
  settings grid stacks in one column, and content scrolls instead of clipping
  off the side.
- Settings ▸ License lets you install a license file without sync signed in;
  the file is kept on the device and applied when sync turns on.

## 26.10.29.43

### Fixed

- Settings and other dialogs fill the phone screen: section tabs wrap, the
  settings grid stacks in one column, and content scrolls instead of clipping
  off the side.

## 26.10.29.42

### Added

- Android phone layout modelled on Termius: top bar, section drawer, tab
  switcher, overflow and context menus as action sheets, and an extra-key
  row above the soft keyboard on terminal tabs.
- The Android launcher icon is the TermiPort mark (adaptive mipmaps), not
  the Tauri placeholder from `tauri android init`.

### Fixed

- Opening the vault on Android no longer fails with `try_lock() not
  supported` on app-private storage; one process per package is enough.
- The phone UI loads the vault before optional window APIs that hang on
  Android WebView, so the lock screen and Hosts list appear instead of a
  blank page.
- Publishing an Android APK to GitHub replaces the previous asset of the
  same name, so a rebuilt APK is not left behind on the release.

## 26.10.29.41

### Added

- Import reads a CSV file with a header row: SSH hosts, groups, key
  references and jump hosts. Column names are matched without case, spaces,
  `_` or `-`; `,`, `;` or tab as the delimiter. Password columns are
  reported and not imported. A file that is not UTF-8 can be decoded as
  Windows-1252 or Windows-1251 from Text encoding in the preview.

## 26.10.29.40

### Fixed

- SecureCRT session names and jump references match across Unicode forms,
  including decomposed filenames returned by macOS.

### Added

- Import reads Tabby configurations from a picked file or its detected config
  folder: SSH hosts, groups, key references, jump hosts, forwarding rules and
  supported serial profiles. Missing SSH users default to root; group defaults
  are reported and not applied. Encrypted configs and excessive YAML expansion
  are refused.
- The sync server can answer under former addresses listed in `aliases`,
  so devices set up with an old address keep syncing after the server
  moves.
- Import can read a file or a folder you pick: From file… and From
  folder… on its first step. The format is found from the content, so
  the file name and extension do not matter. An OpenSSH config is read
  from any file. A folder with a `config`, keys or `known_hosts` is read
  as an `.ssh` folder under any name, such as a copied `.ssh` folder from
  another computer: hosts, keys, known hosts and forwarding rules come
  from that folder, and `~/.ssh/…` paths in the config point into it. A
  key that is not there is a warning on the host. A picked `.ppk` file
  opens the key sheet. The first step always lists the supported formats,
  and a file in none of them gets the same list in the message.
- Import reads PuTTY and KiTTY sessions from a `.reg` export, a session
  file or a sessions folder, found from the content. The PuTTY sessions
  folder (`$PUTTYDIR/sessions`, `~/.config/putty/sessions` or
  `~/.putty/sessions`) is also a source on the first step when it exists.
  Hosts come with their address, port, user name, agent forwarding,
  keep-alive and forwarding rules; KiTTY folders and sub-folders become
  groups. A key file a session names is not opened while scanning: it is
  a row under Keys, read on request with Read, Read all or Choose file…,
  then imported and linked to the host. A `.ppk` is stored as an OpenSSH
  key; an encrypted key asks for its passphrase, which can be saved. A
  host whose key was not read is imported without a key, and the path
  goes to its Notes, together with the settings TermiPort does not run
  (proxy, remote command, X11 forwarding, login command). Serial
  sessions become serial profiles, with the same Skip, Update or Copy for
  those already saved. Telnet, raw, rlogin, SSH-1 and serial sessions with
  a setting TermiPort lacks are listed under Not imported with the
  reason. Saved passwords are not read.
- Import reads MobaXterm sessions from `MobaXterm.ini` or a `.mxtsessions`
  export, found from the content. SSH sessions come with their address,
  port, user name, agent forwarding and comment; session folders become
  groups. A gateway of a session becomes a jump host, in the order
  MobaXterm lists them: a gateway that is another session of the file or
  a host already saved is linked, any other is created as a host. A key
  file a session names is a row under Keys, as for PuTTY, and is not
  opened while scanning. The proxy, remote command, X11 forwarding and
  gateway key of a session go to its Notes. Telnet, RDP, VNC, SFTP,
  browser, SSH-1 and serial sessions are listed under Not imported with
  the reason. Saved passwords are not read.
- Import reads SecureCRT sessions from the `Sessions` folder of its
  configuration, from a copy of that folder picked with From folder…, or
  from one session `.ini` file picked with From file…; the format is found
  from the content. On Windows, `%APPDATA%\VanDyke\Config\Sessions` is
  also a source on the first step when it exists. SSH sessions come with
  their address, port, user name, keep-alive and description; session
  folders become groups. A session whose firewall is `Session:<name>`
  gets that session as its jump host; if that session is not in the
  import, the host is imported without a jump host and a warning says so.
  A key file a session names is a row under Keys, as for PuTTY, and is
  not opened while scanning. Any other firewall of a session goes to its
  Notes. Telnet, RLogin, RDP, raw, TAPI, SSH-1 and serial sessions are
  listed under Not imported with the reason. The XML export and port
  forwarding rules are not read yet. Saved passwords are not read.

### Changed

- The About window links to termiport.com, and sync setup offers
  the official TermiPort server.
- Termius is a source in the Import dialog, with the same preview, Skip,
  Update or Copy for hosts that are already saved, and Put into. Saved
  passwords come only with Also import saved passwords, which is off by
  default. The separate Import from Termius… item is gone; a shortcut set
  for it now opens Import, unless Import has its own.

## 26.10.28.39

### Added

- PuTTY private keys (`.ppk`, versions 2 and 3) can be added from a file
  or pasted, plain or encrypted. They are stored as OpenSSH keys; an
  encrypted one keeps its passphrase. The key comment becomes the key
  name. Format 1 is refused with a hint to re-save it in PuTTYgen.
  Import from `~/.ssh` takes unencrypted `.ppk` keys the same way; an
  encrypted one is listed with a hint to add it in Keys.

### Changed

- One Import dialog (Shell → Import…, and Import… in the Hosts pane and
  the empty host list) replaces Import from ~/.ssh…: source, preview,
  result. In the preview, Put into chooses the top level, an existing
  group or a new group. A host that matches a saved one by address, port
  and username is skipped by default and can be updated with what the
  source adds or imported as a copy. Jump hosts a selected host needs are
  selected with it.

### Fixed

- Automatic reconnect follows the host's current setting when a session
  ends, not the one it had when the tab was opened: turning Reconnect on
  or off for a host or its group applies to tabs that are already open.
- `termiport-license issue` names `--perpetual` next to `--until` in its
  usage line, so the error for a missing expiry shows both choices.

## 26.10.28.38

### Changed

- With Reconnect on, a session the server or device closes, with any
  exit status, also reconnects after the pause; before, only a dropped
  connection did. The bar shows `Session closed` or the exit code with
  the countdown.
- Locking now covers local terminal tabs too: the lock screen shows
  over them and typing into them is refused until unlock. A new local
  tab cannot be opened while locked.
- Switching to the Hosts tab always opens the Hosts section, so a typed
  host name no longer lands in the SFTP or another section left open
  before. TermiPort also starts on Hosts instead of the last section.

### Fixed

- After switching tabs with ⌘+digit, typing could go to the hidden
  Hosts search instead of the terminal until it was clicked.

## 26.10.26.37

### Added

- A tab can be renamed: Rename… in its context menu or a double-click.
  The name stays until the tab closes; an empty name brings back the
  title the terminal sets.

## 26.10.26.36

### Added

- A serial profile can be saved without a port. The Port list in the profile editor starts with Ask when connecting, which is what a new profile has; choosing it drops the USB identity, and the profile list shows Ask when connecting where it shows the port. Connect on such a profile, from the list, its context menu or the editor, first asks for the port in a Connect dialog with the same live list as quick connect (Other… takes a typed path, and with no ports it says `No serial ports found`); Cancel connects nothing. The port chosen is used by that tab only and is not written to the profile, so the profile keeps all its other settings for any device. Reconnect of the tab finds the same device again, also by its USB identity, and the next Connect asks again.

### Changed

- A TermiPort older than this version lists a profile without a port as `saved by a newer TermiPort`: it cannot connect, edit or duplicate it, and can delete it. Sync and unlocking are not affected.
- Tabs in the tab bar are narrower: at most 160 px instead of 240 px.
- When the tabs do not fit in the window, the tab row scrolls with the mouse wheel or a trackpad swipe, without a scroll bar. The tab you switch to scrolls into view. The Hosts tab stays in place.

## 26.10.26.35

### Added

- SFTP tabs have a Disconnect button in the host pane, next to its name, and a Disconnect item in the tab's context menu. It closes the connection and keeps the tab, which shows `Session closed` with Close and Reconnect; the tab does not reconnect by itself, even when Reconnect is on for the host. When transfers are running it asks first and cancels them. It is disabled until the tab is connected.
- Each SFTP pane has Back (⌘[), Forward (⌘]) and Up (⌘↑) buttons before the filter field, with the keys in their tooltips, and its own history of the folders it has shown. Back and Forward are disabled when there is nowhere to go, and Up is disabled at `/`. Going to a folder by a row, a breadcrumb, a typed path or Up adds the folder you left to the history and clears Forward; Refresh and a folder that cannot be opened do not change it. ⌘[ and ⌘] work in the file list like ⌘↑ does.

## 26.10.26.34

### Added

- SFTP tabs. The new SFTP section of the sidebar (⇧⌘F by default, also Shell ▸ SFTP) lists the hosts; Enter opens an SFTP tab to a host, and the search field takes `user@host:port`. Open SFTP is in the host's context menu and in the context menu of an SSH tab, which opens the SFTP tab right after it; an SFTP tab has Open SSH in its menu. The tab has two panes, this computer and the host, each with breadcrumbs, a filter field that also takes a typed `/path` or `~`, hidden files on demand, sorting by name, size or modified time, and a list that takes the keyboard: arrows, ⇧ to extend, ⌘A, Enter, ⌥↩ to copy the selection to the other pane, ⌘↑ for the parent folder, ⌘I for Info and ⌘⌫ to delete on the host.
- New Folder on both sides; Rename, Delete and Info on the host; Info and Show in Finder on this computer.
- Drag and drop. Files and folders dragged from Finder onto the host pane upload into the folder under the pointer (a folder row, or the folder the pane shows), which is outlined while the pointer is over it; a drop anywhere else on an SFTP tab does nothing. Between the panes, pressing a row and moving 4 px drags the selection with a label that follows the pointer (`report.pdf`, or `3 items`); releasing over the other pane's list or a folder row copies there, and releasing anywhere else or pressing Esc cancels.
- Download to… in the context menu of a host row copies the selection into a folder chosen in the system dialog, and the result line of a finished download has Show in Finder.
- On macOS every file a download writes to the computer gets the `com.apple.quarantine` attribute, as a browser download does, so macOS checks it before it is opened for the first time. Uploads and folders are not marked.
- Upload and Download of files and folders with a queue per tab, progress with the speed, Cancel and Cancel All, and a result line. A name that already exists asks what to do: Stop, Skip, Keep Both, Replace for a file or Merge for a folder, each with Apply to all. A file that fails asks Stop or Skip. Files are written under a temporary name and renamed when complete. A tab with a transfer asks before it closes, and so does Quit.

### Changed

- The sidebar has Terminal, Serial and SFTP above the divider, then Hosts, Keys and Known Hosts; Serial moved up from below the divider.

## 26.10.26.33

### Added

- Auto-lock: the vault locks the same way as Lock Vault after a period without input (15 minutes by default; 1 minute to 4 hours or never, in Settings → Security) and when the computer locks or sleeps (can be turned off there). Terminal output does not count as activity; open connections stay up, as with Lock Vault.

## 26.10.26.32

### Added

- More… in the Serial quick connect holds the rest of the port settings: data bits, parity, stop bits, flow control, what Enter sends, local echo, logging and reconnect. The values are remembered on this computer, a reconnect of the tab keeps them, and Save as Profile… fills the editor with all of them.

## 26.10.25.31

### Added

- Serial connections. The new Serial section of the sidebar (⇧⌘S by default, also Shell ▸ Serial) has quick connect, where you choose a port from the live list (Other… takes a typed path) and a baud rate and press Connect, and saved profiles: name, port, baud rate (Custom… takes 50–4000000), data bits, parity, stop bits, flow control (none, XON/XOFF, RTS/CTS), what Enter sends, local echo, logging and reconnect. A profile has its own editor, Connect, Edit…, Duplicate and Delete… in its context menu, and syncs, backs up and restores with the rest of the vault. Save as Profile… in a quick connect tab's context menu opens the editor filled in with what the tab uses.
- A serial profile remembers the USB identity of its port. When the saved path is gone, Connect opens the one listed port with the same identity and the tab says where the device is now; with no such port, or with several, the tab shows an error with Edit Profile…. A port is opened exclusively, so one that is in use is reported, not shared.
- The context menu of a serial tab: Reconnect, Send Break, DTR and RTS, Start Logging / Stop Logging, Show Log in Finder, Edit Profile… or Save as Profile…, Close. When the device is unplugged, the tab says "the device was disconnected"; with reconnect on it shows "Disconnected: … Waiting for the device…", looks for the device every second and opens it again with the logging, DTR and RTS it had; Cancel stops the wait.
- Session logs of a serial tab: the bytes the device sent, one file per opened session, switched per profile and from the tab. Settings gets a Serial section with the Log folder (Choose…, Use Default, Show in Finder); the default is `~/Library/Logs/TermiPort/Serial`. Logs are not encrypted and hold everything the device sent.
- Keyboard shortcuts you can change. Settings gets a Keyboard section that lists every command of the menu and the tab bar with its shortcut: click a field and press the new keys, ⌫ removes the shortcut, Esc cancels, Reset restores one row and Reset All, after a confirmation, all of them. A change works at once in every window and in the menu and survives a restart; the shortcuts are kept on this computer and are not synced. Quit (⌘Q) and Select All (⌘A) cannot be changed, every other shortcut needs ⌘ (⌃Tab excepted), and a refused shortcut names its reason: a standard menu item, a macOS key, a list key (⌘I, ⌘D, ⌘⌫, ⌘↑) or the command that already has it. Keys are taken by the physical key, so a shortcut recorded on a Russian layout works on any layout. Show Hosts Tab, Show Tab 2 … 8, Show Last Tab and Cycle Tabs can be changed too.
- Export Settings… and Import Settings… in Settings ▸ General, for moving the settings to a new computer. `TermiPort Settings.json` holds the terminal settings, the agent settings, the serial log folder and the shortcuts, and nothing from the vault, the sync account, the license or the security settings. Import asks first and lists what it will change, including the agent settings and a shortcut that loses its key to the file; it needs the vault unlocked. A setting missing from the file keeps this computer's value, what this version does not know is skipped and listed, and one invalid value refuses the whole file and changes nothing.

### Changed

- The sidebar has Terminal at the top, separated by a divider from Hosts, Serial, Keys and Known Hosts. Terminal opens a local terminal (⌘T by default); the shortcuts of Terminal, Hosts, Serial and Keys show in their tooltips. The "+" button is gone from the tab bar, and Shell ▸ New Tab is now New Terminal.
- Hosts, Serial and Keys lists take ⌘I (edit; Rename… in Keys) and ⌘⌫ (delete) by the physical key, Hosts and Serial also ⌘D (duplicate), and Hosts also ⌘↑ (parent group), so they work on a non-Latin layout. The shortcuts of the menu and of the tooltips come from one table.

## 26.10.25.30

### Added

- Port forwarding rules on hosts: local, remote and SOCKS (4, 4a and 5). The host editor gets a Port Forwarding section; Add Forward… opens a sheet with the type, a label, the listen address and port, the destination and "Start with the connection". Listening on an address other than loopback shows a warning. A host can have up to 64 rules; they sync, back up, restore and duplicate with it.
- Rules with "Start with the connection" start when a terminal tab to the host connects. The tab's context menu has Port Forwarding…, a dialog to start and stop each rule that shows its state, the addresses it listens on and its open connections. A rule that fails to start with the connection also shows a notice in the tab. A tab running forwards shows ⇄ after its title; a host with rules shows ⇄ in the list, and the search matches rule labels.
- Tunnel tabs: Open Tunnel in the host's context menu connects without a terminal and starts the host's "Start with the connection" rules, or all of them when none has it; Start Forward starts one rule. A rule runs in one tab at a time; starting it in another tab says it is already running there.
- After an automatic reconnect the rules that were running start again.
- A forwarded connection whose program on this computer stops reading is closed once 16 MiB of its data is waiting and nothing has been read for 10 seconds, and the rule's state says why; while it waits, the tab's terminal and other rules pause.
- Import from `~/.ssh` turns `LocalForward`, `RemoteForward` and `DynamicForward` into rules, applying `GatewayPorts` and `ClearAllForwardings` as OpenSSH does; forms TermiPort does not run (Unix sockets, `RemoteForward` without a destination, port 0, `${VAR}`) stay in the host notes. The import summary counts the rules.

## 26.10.23.29

### Added

- License revocation list. The vendor adds revoked licenses to a signed list (`termiport-license revoke`), the developer's server serves it, and the app, after each update check, passes it to its sync server, which revokes every license on it, also from a list older than the one it keeps, and revokes the licenses of the kept list again at start. A server never connects anywhere for the list itself; the admin can also install it with `license revocations install FILE`, and `license revoked` shows the installed list.

### Changed

- Update notes are signed separately from the archive. The app shows the notes of an update only when their signature verifies; an update whose notes are not signed is offered without them.

### Fixed

- Cancel or Esc on the connect card of a tab that was connected before, and locking the vault while such a tab reconnects, stop the attempt and keep the tab with its output, under the Disconnected bar; before, the tab closed. A tab that never connected still closes.
- An address typed in the Hosts search can be connected even when it is part of a saved host's address (`10.0.0.1` with `10.0.0.10` saved): text with `.`, `:` or `@` gets a quick-connect row below the matching hosts unless it is exactly a saved host's name or address.
- A session that ended with an exit status is shown as ended, not as a dropped connection, also when the server closes the connection without closing the channel, and a session closed without an error is shown as closed; neither reconnects.
- When the server breaks the connection during sign-in (for example, after too many authentication failures), the tab reports a sign-in error and does not reconnect.
- Saving a backup writes a new file and puts it in place of the old one only once it is complete; before, a failed write (full disk, removed drive) could leave neither copy.
- A damaged Termius database no longer crashes the app during import; the import reports an error.
- Erase All also removes Secure Enclave keys that have no key record left; before, the app kept offering to restore them.
- Closing the Termius import, SSH import or backup dialog drops what it read (Termius passwords and keys, backup contents) at once, and Termius passwords and private keys are zeroed when freed; before, they stayed in memory until the vault was locked or the next scan.
- Adding a device with the sync password has its own limit of five tries a day, and a correct password does not count; before, it used up the tries of the recovery code even when the password was right. When the tries run out, the app falls back to approval from another device, as for a wrong password.
- The account's address gets a letter when a device joins with the sync password, and one for every device removed because a new device took its place on the same computer after approval or recovery; before, both happened without a letter.
- With PostgreSQL, the server gives up on connecting to the database after 5 seconds unless `connect_timeout` is set, and a request that waits more than 10 seconds for a free connection fails instead of waiting forever.
- With PostgreSQL, a connection whose request was dropped while waiting for its turn to write is closed instead of going back to the pool, where the next request would have waited behind it.
- PostgreSQL errors in the server log leave out the error detail, which can hold values from the rows; the code, message, table and constraint stay.
- `import-sqlite` no longer writes to the SQLite file: it reads it as one snapshot and refuses a file from another version instead of bringing it up to date.
- The server writes update descriptions and the revocation list through a temporary file of its own and flushes the directory after the rename; before, two writers at once shared one temporary file, and a power loss right after a write could lose it.
- Making a backup no longer leaves pieces of the unencrypted contents in freed memory while the buffer grows.

## 26.10.23.28

### Changed

- The Server address field of sync setup comes filled in with the TermiPort sync server; another address can be typed over it.

## 26.10.23.27

### Added

- Host and group setting Reconnect: when the session in a tab drops, the tab connects again after the set pause (1–3600 s, 10 by default) and keeps trying while the error is one a retry may fix (the network, a timeout, a jump host). The bar shows the countdown with Reconnect Now and Cancel. Off unless turned on.

### Changed

- Enter in the Hosts search field connects only when the list has a single row; with several matches it does nothing. Before, it opened the first of them.

### Fixed

- The bar at the bottom of an ended session no longer covers the last lines of the terminal.
- The host editor shows Forward agent and Forwarded keys inherited from the group; before, they read as the default.
- Reconnecting a tab goes on below the earlier output; before, the new session was written over it from the top of the screen.
- With PostgreSQL the server no longer logs a notice that `termiport_schema` already exists at every start and every command.

## 26.10.23.26

### Added

- Settings ▸ General ▸ "Close the tab when its session ends without an error". Off by default.

### Changed

- When the session in a tab ends (the shell exits, the connection drops), the tab stays open with its scrollback: the terminal shows "[session closed]", and the bar at the bottom offers Close and Reconnect. A program cut off while it held the whole screen (an editor, `top`) no longer hides the scrollback. Before, the tab closed when the shell exited without an error; the new setting brings that back.
- Pressing ⌘W again in the Close “…”? dialog closes the tab, as ⌘Q does in Quit TermiPort?. The second press counts only half a second after the dialog opens.
- Clicking Synced at the bottom of the sidebar syncs at once and shows Syncing until it ends; before, it opened Settings ▸ Sync. Sync Needs Attention still opens Settings. While sync is off the sidebar shows Not syncing, which opens Settings ▸ Sync to set it up.
- The first tab no longer sits right against the window buttons.

## 26.10.23.25

### Added

- Perpetual licenses: `termiport-license issue --perpetual` instead of
  `--until` issues a license that never expires. The app shows it as
  valid with no end date, `license show` and `license list` on the server
  as perpetual.
- Revoking a license on the server: `license revoke EMAIL|ID` removes the
  license from its account and refuses to install it again;
  `license revoked` lists the revoked licenses. `license remove` still
  only takes a license off an account.
- The About window shows the account's license: who it is issued to and
  until when, or the free plan.
- The server can keep its data in PostgreSQL: `[database] postgres` in
  the config (or `TERMIPORT_SERVER_DATABASE_POSTGRES`) takes a connection
  string, and the server creates and migrates its tables there. Empty
  keeps SQLite in `server.db`. `server.key` stays in the data directory
  with either. `[database] password_file` reads the password from a file,
  like `smtp.password_file`.
- `termiport-server import-sqlite [FILE]` copies an SQLite database into
  an empty PostgreSQL one in a single transaction; devices keep their
  tokens.

### Changed

- `termiport-server backup` refuses with PostgreSQL: back up with
  `pg_dump` and copy `server.key`.
- The systemd unit starts after `postgresql.service`.

## 26.10.23.24

### Changed

- Without a license an account syncs up to 3 active devices instead of 2.
- The public README on GitHub has a Licenses section: the free limit,
  what a license gives, how to install it and what happens when it expires.
- The READMEs now say that a new device signs in with the password and the
  second factor; approval from a connected device is only a fallback.
- The public GitHub repository keeps only the latest release:
  `scripts/publish-github.sh` deletes older releases and their tags.
- The public GitHub repository has the CHANGELOG in English and Russian,
  and its README links to it.

### Fixed

- Locking the vault in the middle of a sync could briefly leave the old
  sync status on screen instead of “locked”.

## 26.10.23.23

### Added

- `termiport-server license list` shows every account with a license: license id, state and active devices against the limit.
- Every release has the license tool for macOS, `termiport-license-VERSION-macos-aarch64` and `-macos-x64`, next to the .dmg files, so licenses can be issued without Rust. `scripts/publish-mac.sh` uploads the macOS files and attaches them to the release.
- Intel Macs: every release has `TermiPort_VERSION_x64.dmg` next to the Apple silicon `TermiPort_VERSION_aarch64.dmg`, and each app updates to the build for its own processor.
- Releases are also published to a public GitHub repository: the .dmg files with the changelog in English, and a README for users. `scripts/publish-github.sh` publishes them after `publish-mac.sh`.

### Changed

- The sign-up form asks for an invite code only when the server signs up by invitation.
- Updates come from the developer's server whether sync is on or not; the update dialog no longer sends you to set up sync. A self-hosted sync server does not serve updates. Update checks and downloads need no account and are limited to 60 an hour per IP address.

## 26.10.23.22

### Changed

- The license has its own Settings tab, Settings → License, instead of a section in Settings → Sync. Without sync it explains that the license belongs to the sync account and opens the Sync tab.

## 26.10.23.21

### Changed

- Licenses belong to users, not servers. Any server, the main one or a self-hosted one, takes any number of accounts for free, each with 2 active devices; a license issued for an account's email raises that account's device limit on whichever server it uses, and changes nothing for other accounts.
- Settings → Sync → License shows the account's license, its expiry and the active devices against the limit; **Install License…** installs a license file.
- Server: `license install FILE` installs a license on the account with the license's email, `license show EMAIL` and `license remove EMAIL` show and remove it. `account plan` is gone; the `mode` and `[hosted]` settings are ignored with a warning in the log.
- The server trusts the TermiPort vendor key, so it accepts licenses signed with it; before, every license was refused.

### Fixed

- The Hosts search no longer adds a "Connect to …" row under the hosts it found; quick connect is offered only when no host matches.
- The "agent forwarding is on" message is now a line in the terminal before the shell's output; it was a notice over the terminal that hid the first lines of the prompt.

## 26.10.23.20

### Added

- **Back Up…** (Shell menu) saves hosts, groups, keys with their passphrases, saved passwords and known hosts to a file encrypted with a backup password of at least 8 characters. The password does not depend on this computer, so the backup restores on any device. Secure Enclave keys stay out: they cannot leave the Mac.
- **Restore from Backup…** (Shell menu) opens a backup with its password, shows what it holds and adds only what is missing: nothing already here is deleted or overwritten, and links between hosts, groups and keys are kept.
- Settings → Sync shows the server license: its state, expiry, grace period, limits, current usage and how to renew it.
- In-app updates through the sync server: with sync on, TermiPort looks for a newer version at launch and on **TermiPort → Check for Updates…**, shows what is new and installs it with one click, then restarts. Only updates signed by the vendor's key install. Without sync, the dialog points to Settings → Sync.
- Server: `termiport-server update install MANIFEST ARCHIVE` serves an app update to devices, `update show` lists what is served.

## 26.10.22.19

### Added

- Select several hosts and groups with ⌘-click, Shift-click, Shift-arrows or ⌘A and delete them together; deleting a group takes its subgroups and hosts with it.
- **TermiPort → Erase All Data…** deletes every host, group, key and known host on this computer and on every device that syncs with it. Sync settings stay.

### Changed

- Import and Import from Termius… moved from the Hosts sidebar to the Shell menu: they bring in keys and known hosts too, and the buttons no longer vanish once hosts exist.
- A group row counts the hosts in all its subgroups and shows how many subgroups it has, instead of only the hosts placed directly in it.

## 26.10.22.18

### Added

- **Import from Termius** (macOS): Hosts → Import from Termius… reads the local Termius vault and brings over groups with their defaults, hosts with user, port, password and key, keys with their passphrases (FIDO keys become security keys), and known hosts. Tags and snippets go to the host's Notes. Running it again adds only what is missing. macOS asks once for access to the Termius key in the Keychain.

### Fixed

- If signing in to sync fails after the second factor is accepted — a lost connection, an outdated server — Continue now retries without a new code instead of reporting that the sign-in challenge expired.
- If signing in fails right after a sync password reset, the sign-in form comes back with the new password instead of leaving the spent reset code on screen.
- A sync server too old for the app now says it needs an update instead of reporting "not found".

## 26.10.22.17

### Changed

- Closing a tab with the mouse — the ×, a middle click or the context menu — asks for confirmation, as ⌘W does, while its session is alive.
- `invite list` shows when a used code was used instead of its expiry; an expired one shows `expired` with the date.

### Fixed

- After a sync password reset, signing in on another computer with the new password and the second factor no longer waits for approval from another device. Needs the updated sync server.
- Reinstalling TermiPort or signing in to sync again on the same computer replaces that computer's old device instead of leaving it behind and taking another seat. Needs the updated sync server; devices left over from earlier builds are removed by hand in the device list.
- The Settings window keeps one size on every tab instead of resizing to each page.
- In Settings → Security, each row label now sits level with the first line of its data instead of floating above it.
- Settings → Security row labels use the muted colour, so a label is no longer the same colour as the data beside it.
- The Settings section tabs no longer sit flush against each other: there is space between them.

## 26.10.22.16

### Added

- Server administration: `invite list` shows every issued code with its address, dates and status, and `invite revoke EMAIL` drops an address's still-active codes. The old `invite` command is now `invite issue`.

### Changed

- Settings open in tabs — General, Security, Agent and Sync — so no page is crowded or scrolls.
- The accent color follows the terminal theme instead of a fixed blue, so the window keeps one palette.
- **Version format is `YY.M.D.N`** (was `YY.M.D build N`). Git tags: `vYY.M.D.N`.

### Fixed

- A "too many attempts" message now says how long to wait before trying again.
- Mail from the sync server arrives in the app's language, not the computer's.

## 26.10.22 build 15

### Added

- Forgot Password? on the sync sign-in form: the server mails a reset code, or its administrator issues one. After the new password the app asks for the second factor again if the account has one; a recovery code used for the reset also adds this device.

## 26.10.22 build 14

### Changed

- The sync server packages are built for every release and attached to it.

### Fixed

- The sync password hint no longer says the password protects the account keys: it is for signing in only, and your data opens with your devices or the recovery code.

## 26.10.22 build 13

### Added

- Packages for the sync server: a Docker image, deb for Debian 12 and 13, rpm for ALT p11 and Sisyphus, with a hardened systemd service.
- Server administration: `device list EMAIL` and `device revoke EMAIL DEVICE_ID`. Revoke signs the device out, asks the other devices to rotate keys and mails the user.
- Server settings `[connections] max` (default 1000) and `[connections] waits_per_account` (default 16).

### Changed

- The sync server refuses to run as root on a data directory owned by another user, and requires `public_url`.

### Fixed

- Device approval: the sync server can no longer slip in its own key or a different approving device. If the approving device changes, TermiPort asks you to compare the codes again.
- After a device is revoked, the server can no longer cancel the key rotation.
- The server checks rosters signed with the recovery code against the account's recovery key.
- Recovery works when the account is at its device limit; the recovered device is read-only until a lost device is revoked.
- An admin-revoked device no longer breaks key rotation; it leaves the device list at the next rotation.
- Server: parallel guessing no longer gets past the limits on sign-in, second factor, password confirmation and password reset; failed second factors during a reset count too.
- Server: someone guessing your password no longer blocks password confirmation on your own devices.
- Server: password hashing, connections, request headers and the per-address limits are bounded, so a flood of requests cannot exhaust its memory or open files.
- Server: email changes are limited to 5 a day per account.
- Sync warnings (older data on the server, recovered device, rotation due) stay until dismissed, also across lock and restart.
- Records this device cannot open no longer stop re-encryption after a key rotation.
- An approval opened in another window shows the codes too, instead of waiting with Approve disabled.
- If the vault locks during an approval, the approval closes with a note to start again on the new device instead of returning on every unlock.
- Locking the vault while signing out or confirming the password no longer leaves a hidden prompt that blocks tab shortcuts and menu commands.
- Turning on the authenticator code asks for the sync password again if the confirmation has expired, instead of failing.
- The question about replacing the sync recovery code appears once per unlock, not once per window.
- If the saved sync settings cannot be read, sync shows as out of date instead of locked; Sign Out and the vault password change work again.

## 26.10.22 build 12

### Added

- Sync between devices through your own server (Settings ▸ Sync): sign in or create an account with email and password, with an optional authenticator code or security key. Data is end-to-end encrypted; the server sees only ciphertext.
- A new device joins only when an already signed-in device approves it after both show the same code, or with the sync recovery code.
- Sync devices list with Rename and Revoke; Security with two-factor, password, email and recovery code changes; Delete Account.
- Sync status indicator in the sidebar.
- The sync server `termiport-server`: free for one account and two devices, more with a license.

### Fixed

- After unlocking with the recovery code, the app asks for a new code again on every unlock until it is replaced, even after a restart or a lock.
- If the vault locks while a new recovery code is on screen, the next unlock asks to replace it, since that code may never have been stored.
- Add Backup Key with a mistyped recovery code fails at once, before the new key is inserted and touched.
- Dialogs opened from Settings no longer reappear by themselves after a lock and unlock.
- In password mode, Use a Security Key Instead of the Password no longer disappears from Settings after a lock and unlock.
- An update from the old TermPort build no longer starts with an empty vault when the old build was running at the first launch.

## 26.10.21 build 11

### Changed

- Pressing ⌘Q again in the Quit TermiPort? dialog quits. A quick double press does not: the second press counts only half a second after the dialog opens.

## 26.10.21 build 10

### Fixed

- Remove on the only security key in Settings now opens Switch Back to Master Password instead of being greyed out.
- Dialog buttons no longer touch the bottom edge when the dialog scrolls, as in Settings.

## 26.10.21 build 9

### Fixed

- The Touch ID button on the lock screen no longer sits flush against the security key button or the password field.

## 26.10.21 build 8

### Changed

- The lock screen no longer starts Touch ID by itself: it waits for the master password or a press of the Touch ID button.

## 26.10.21 build 7

### Added

- The master password can be backed by a code from an authenticator app (TOTP): Settings → Security → Ask for an authenticator code. Setup shows a QR code and the key as text; turning it on needs the master password and a code from the app. After the password, TermiPort asks for the 6-digit code before it shows the vault or lets the agent serve keys. A one-time recovery code is shown at setup: it replaces the code once if the app is lost and turns the code off. Wrong codes make you wait longer and longer, up to 5 minutes. Touch ID unlock does not ask for the code, and switching to a security key removes it. The code does not encrypt the vault: a copy of the vault file still opens with the password alone.
- The About window shows the copyright (© 2026 Yuriy Khachaturian, all rights reserved) and a link to yukh.net. The app bundle carries the same copyright, and the repository has a LICENSE file.

### Changed

- Touch ID unlock now works together with a security key. With a key enrolled the vault opens only with that key, a backup key or the recovery code, and the password is off; Touch ID unlock can stay on. The lock screen offers it next to the key, and turning it on in Settings asks for a touch of one of the enrolled keys. Touch ID stays on when you switch between the password and a security key. If the key it was set up with is removed with the recovery code, Touch ID unlock turns off and asks to be turned on again.
- Turning on a security key now warns that afterwards the vault opens only with this key or a backup FIDO2 key added later, and that password unlock (together with the authenticator code) is turned off, while Touch ID unlock stays on.

## 26.10.21 build 6

### Added

- Quit (⌘Q) asks for confirmation first, so a slip of the finger no longer ends every session. Closing a tab with a live session (⌘W) asks too; tabs whose session has already ended close at once. Cancel is the default button.
- Creating the master password offers Touch ID unlock right away (the checkbox is on by default when the Mac has Touch ID with a fingerprint enrolled), so it no longer has to be turned on later in Settings.
- Settings → Security has a Change Master Password… button (the same dialog as in the TermPort menu).
- A hardware security key (FIDO2, for example YubiKey) can replace the master password: Settings → Security → Use a Security Key Instead of the Password. The vault then opens with the key and its PIN; up to 8 keys can be enrolled as backups, and an optional one-time recovery code opens the vault when no key is at hand (TermPort then asks to replace it). Touch ID is not used in this mode. Switching back to the master password sets a new password.

### Changed

- The app is now called TermiPort (bundle id `app.termiport.desktop`). On first start it moves the data of the old TermPort (vault, keys, agent socket, settings) to the new place and leaves a link at the old path, so `IdentityAgent` lines in `~/.ssh/config` keep working. If the old TermPort is still running, its data is used in place and moved on the next start. Environment variables are now `TERMIPORT_*`.
- While TermPort is locked, local terminal tabs keep working: you can type in them and open, switch and close tabs. Only hosts, keys and connections stay locked; the lock screen now appears in the Hosts tab and over SSH tabs instead of covering the whole window. Settings ▸ Agent can be viewed but not changed until you unlock.

### Fixed

- Interface text (tabs, menus, panes and dialogs) no longer takes the terminal theme's text colour as is: with bright themes such as Homebrew it was glaring green. It now uses a soft neutral colour with a slight tint of the theme, and panel backgrounds are neutral grey.
- The Font size in Settings now scales the interface text too, not only the terminal.
- Tabs stand apart from each other and from the tab bar: each tab has its own lighter background with a gap between tabs, and the active tab is the lightest.
- A security key that is not touched in time is now reported as a timeout, not as a refusal (YubiKey answers “operation denied” when the wait runs out).
- Cancelling a security key request now stops the key at once: it stops blinking and is free again, instead of waiting for a touch for about 30 more seconds.
- Field and checkbox labels in Settings and other dialogs are now as bright as the values next to them; before they were dimmed and hard to read.

## 26.10.21 build 5

### Added

- Built-in SSH agent: programs such as `ssh` and `git` can use the keys in the vault through TermPort's agent socket. Settings ▸ Agent shows the socket path and the two lines to copy: `export SSH_AUTH_SOCK=…` for the shell and `IdentityAgent …` for `~/.ssh/config`.
- Local tabs get `SSH_AUTH_SOCK` pointing at the agent, so `ssh` in a local tab uses the vault keys (can be turned off in Settings ▸ Agent).
- When a program asks the agent for a key, TermPort can ask first: "Allow … to sign in to … with key …?" (Enter and Escape deny; always for forwarded requests, except with keys that ask for Touch ID or a touch themselves, and for local programs when "Ask before each use of a key by a local program" is on). It also asks for a key's passphrase when one is needed, and, while the vault is locked, offers to unlock it ("When the vault is locked": Ask to unlock or Refuse). If no TermPort window is open, the main window opens with the question.
- Settings ▸ Agent: turn the agent on or off, restart it, choose what happens while the vault is locked, and see the recent agent requests.
- Agent forwarding per host and group: "Forward agent" (off by default, inherited from groups) lets programs on the remote host, such as `ssh`, `git` or `sudo` through `pam_rssh`, use your keys while you are connected; "Forwarded keys" chooses which keys it offers (this host's keys, all keys or chosen keys). Requests from a forwarded agent are asked about in the tab, with the tab's name in the question; a tab with such a question is marked as waiting and adds "— waiting for input" to the window title, and closing the tab ends its forwarded requests. Host cards show a "forwards agent" badge.
- Import from ~/.ssh takes `ForwardAgent yes` and `no` into the host's "Forward agent" (a `no` is stored on the host when it would otherwise inherit forwarding from its group); a socket path or variable as the value turns forwarding on with a warning, and `IdentityAgent`, `SecurityKeyProvider` and `AddKeysToAgent` are skipped with a warning (`AddKeysToAgent` in the system file is still skipped without one).
- Secure Enclave keys: Keys ▸ + Key ▸ Create Secure Enclave Key… makes a key that never leaves this Mac's Secure Enclave, protected by Touch ID or the Mac's password, by Touch ID only, or (under Advanced) with no prompt. Sessions and the agent sign with it; Touch ID is asked for in the tab with Skip This Key and Cancel, or by the agent for programs, and a key with no prompt is confirmed like a software key. Locking the vault closes a Touch ID request the agent is showing.
- A vault copied to another Mac marks its Secure Enclave keys as not usable there ("Not usable on this computer", "On <Mac name>"); such keys can be hidden on this computer (Hide on This Computer, Show on This Computer), and hidden keys are left out of the host and group editors.
- Recovered keys: a Secure Enclave key found again after its entry was lost can be restored with Restore Key….
- The Keys pane shows each key's kind (Secure Enclave), its protection, whether it is offered in the agent (Offer in Agent in the key's menu) and whether it is usable on this computer.
- Shell ▸ Keys (⇧⌘K) opens the Keys pane, and pressing it again goes back to the hosts.
- Touch ID unlock: Settings ▸ Security ▸ "Unlock with Touch ID" (turned on with the master password, per computer) lets the lock screen open the vault with Touch ID. The lock screen asks for Touch ID by itself once per lock in the focused window and has an "Unlock with Touch ID" button; the master password always works too.
- While the vault is locked, the agent unlocks it with Touch ID when Touch ID unlock is on, and the unlock card's Unlock button starts Touch ID.
- When Touch ID unlock stops working (the master password was changed by an older TermPort, the Touch ID fingerprints changed, or the vault came from another Mac), the lock screen and Settings ▸ Security say why and how to turn it on again; a Touch ID unlock set up by a newer TermPort is left untouched and reported as such.
- Security keys (FIDO2, such as YubiKey): Keys ▸ + Key ▸ Create Security Key… makes an `ecdsa-sk` or `ed25519-sk` key on a plugged-in security key, with a choice of device when several are plugged in and, under Advanced, the application, storing the credential on the key, requiring the PIN on every use and not requiring a touch.
- Keys ▸ + Key ▸ Import from Security Key… lists the SSH credentials stored on a security key (after asking for its PIN) and adds the chosen ones to the vault.
- `id_ecdsa_sk` and `id_ed25519_sk` files are imported as security keys, by Import Key… and by Import from ~/.ssh, which also links them to the hosts that use them.
- Sessions and the agent sign with security keys: the tab or the window asks you to touch the key, for its PIN when needed (with the number of attempts left after a wrong PIN) and which key to use when several are plugged in and none holds the credential; a key that signs without a touch is confirmed before each forwarded use.
- When TermPort is not in front, a notification "Touch your security key: …" says that a security key is waiting for a touch.
- A security key that another program is using shows as "(busy)" in Create Security Key…, and creating a key on it or importing from it says that the key is busy.
- The PIN and key-choice questions of an agent request close on their own after the same wait as its confirmation, so an unanswered question does not hold up other security key requests.

### Fixed

- When the group chosen in Import from ~/.ssh, in the host editor or as the parent in the group editor is deleted (for example in another window), the choice moves to All Hosts (for a group being edited, back to its current parent) with a note saying so, instead of an empty field and a "group … not found" error on Import or Save.
- Import from ~/.ssh: an `IdentityFile` with only a public key now warns that keys held by another agent are not supported, instead of saying such keys come in a later version.
- Import from ~/.ssh warns about a line such as `HostName a b` or `Port 22 x` (extra arguments, which ssh refuses) and skips it, instead of quietly taking the first value.

## 26.10.18 build 4

### Added

- Several windows: Shell ▸ New Window (⇧⌘N) opens another window with its own tabs, which can be moved to another display. A window's title follows the view in front: the tab in front, or Hosts on the Hosts view (TermPort whenever the vault is not unlocked: on the lock screen, the first-run setup screen and the vault-unavailable screen). While an SSH question (a host key, a password, a one-time code and the like) waits for your answer in a tab behind or while the window is not in front (another TermPort window or another app is), the window's title ends with "— waiting for input", so the Window menu shows which window asks; once you have answered and TermPort is waiting for the server, the suffix goes away. Menu commands and shortcuts act on the window in front; while a file sheet is open or the windows are minimized, they go to the window that was last in front, and a minimized window is restored first, except for Close Tab and the Edit menu commands (Select All, Find, Find Next, Find Previous, Clear Scrollback). Unlocking, locking or resetting the vault applies to all windows; a reset in another window also clears what was typed on this window's lock screen and closes its Reset dialog. The Quit TermPort button on the vault-unavailable screen quits the app, not only that window. Changes made in Settings (⌘,) apply to the other windows; the font size changed with ⌘=, ⌘− and ⌘0 stays per window. Closing a window ends its sessions; ⌘W on the Hosts view of a window with no tabs closes that window when it is not the only TermPort window, the first window too. Only the first window's size and position are remembered.
- TermPort app icon and logo (a green `>_` prompt on black) in place of the Tauri template ones.

### Changed

- TermPort requires macOS 13.3 or later (the interface relies on WebKit features older macOS versions lack).
- Long lists (Known Hosts, the import preview) render only the visible rows, so a known_hosts with thousands of lines stays responsive.
- Known Hosts rows have a fixed height: a key's comment now sits on the hosts line, and a long one is cut off with an ellipsis; hover to see the full text.
- The host editor says why Save is unavailable once the Address has been edited or when editing a saved host: "Address is empty" or "Address must not contain spaces" under Address; the group editor shows "Name is empty" under Name in the same cases.
- While a key is being generated, imported or renamed, or its saved passphrase is changed, the key sheet stays open: Cancel is disabled and Escape and ⌘W do nothing, so closing it no longer looks like cancelling a change that is still written.
- Importing a very large `~/.ssh/config` is much faster.
- Deleting a group says which of its own settings (username, port, password, keys, jump hosts, keepalive) stop applying to the hosts and groups that move out.

### Fixed

- Import from ~/.ssh reads `Match` criteria written as `host=a` or `!user=a,b`, as OpenSSH 10 does, instead of skipping the whole block; a block whose list is empty or starts with `#` is skipped with a warning.
- Import from ~/.ssh does not import a host whose `HostName` has an unknown `%` token (OpenSSH refuses such a host too); before, it was imported with an unusable address. Its other options (keys, known-hosts files, proxy) are not read either.
- Coming back to an open password card, host editor or dialog (after Settings, About or a tab switch) puts focus back in the field you left (if you left a button, on what gets focus when the card or dialog opens, for example the Password field of a password card or Retry on an error card), without selecting its text, so the next keystroke no longer replaces what you typed.
- The passphrase field of the key sheet gets focus again after "Wrong passphrase" or when a key turns out to need a passphrase.
- Import from ~/.ssh reports a `ProxyJump` with quotes, `\`, `$`, backticks or shell operators (for example `ProxyJump "a,b"` or `ProxyJump $GW`) as an invalid jump host list and keeps it in Notes; before, a jump host with those characters in its name was created.
- Saving a host or group whose jump host was created by a newer TermPort version no longer fails with "host … not found"; the link is kept, and loops and the 8-hop limit are still checked, counting that host as one hop.
- Deleting a record or clearing a saved secret no longer leaves the old encrypted copy in the vault's WAL file while TermPort runs.
- A `ProxyJump` in `~/.ssh/config` with an `ssh://` user that percent-decodes to a quote, `\`, `$`, a backtick, a shell operator or a space is now rejected like the same characters written directly.
- Public-key login with an RSA key whose size is not a multiple of 64 bits (for example 2049) no longer fails: the signature had extra leading zero bytes, which OpenSSH rejects.
- `scripts/version.sh` also updates the workspace versions in `Cargo.lock`.
- Reset TermPort closes every open session, local shells and SSH alike, before it deletes the vault, and the Reset dialog says so. Before, sessions left open behind the lock screen took input again once a new master password was set after the reset, so anyone at the computer could get them back without the master password.
- When keepalive is on (the default), an SSH session ends with "timed out while waiting for the server" once the server has accepted no data for four keepalive intervals (2 minutes at the default 30 s), instead of hanging during a large paste. With Keepalive 0 there is no such timeout.
- When a jump host drops the connection, the reason shown is the jump host's own (for example its disconnect message), not "connection lost".
- Saving a host or group is refused when it would make another host's jump route longer than allowed; the error names that host.
- An inherited Jump hosts list is shown, and copied by Override, only up to the host being edited, as the route uses it: a host no longer appears as its own jump host (for example, the bastion of a group shows None).
- Import: each unsupported option in a host's Notes names the file and line it really comes from; unsupported options from `/etc/ssh/ssh_config` are shown once as an import warning instead of in every host's Notes.
- On servers that ask for the password through keyboard-interactive, a wrong or out-of-date saved password, or a typo, no longer ends the login: TermPort asks again, up to 3 typed passwords per hop, shared with the password method. Once they are used up, the login fails at once.
- On keyboard-interactive, a wrong answer to another question (for example a one-time code) no longer ends the login: the server asks again, up to 4 tries per step.
- One-time code prompts (for example "One-time password (OATH)") are no longer taken for the login password or for a password change, whether they come before or after the password: the saved password is never sent to them, and the login password can still be remembered.
- Import: `Host` patterns in `~/.ssh/config` match case-sensitively, as in OpenSSH, so `Host Web` and `Host web` are separate hosts; `Match host` still ignores case.
- Import: `%`-tokens and `${VAR}` in `User` are expanded as OpenSSH does; a value that cannot be expanded is skipped with a warning instead of becoming the login name as written.
- Import: an `@revoked` line of `known_hosts` is imported even when the same host and key are stored as trusted, so a key revoked in `~/.ssh` is refused by TermPort too.
- In the host and group editors and the key sheet, Escape and Tab keep working after Reset to inherited, Override, a chip ×, password Clear/Undo or Remove file: focus moves to the next control instead of being lost.
- The Import from ~/.ssh dialog cannot be closed while an import is being written: Cancel is disabled and Escape and ⌘W are ignored until it finishes.
- When the connection drops while a question waits for you (a host key, a key passphrase, a username, a password or a keyboard-interactive question such as a one-time code), the question closes and the error reads "the connection closed while waiting for your answer" (before: "server closed the connection while waiting for confirmation"); keyboard-interactive questions now close at once instead of staying open until answered.
- Password-change prompts (new, retype, current, old password and the like) are never answered with the saved password; they are always shown to you, even right after a one-time code.
- Import: `ProxyJump none` no longer hides a later `ProxyCommand` (for example one in `Host *`), as in OpenSSH.
- Import: a host whose config ends with no jump host (`ProxyJump none` with no later `ProxyCommand`, `ProxyCommand none`, or a `ProxyCommand` that is not turned into a jump host) connects directly instead of through the jump hosts of the group it is imported into.
- Import: a `ProxyCommand` that runs a jump (for example `ssh -W %h:%p bastion`) and ends with a shell comment is turned into a jump host like one without the comment; one with shell operators, `$`, backticks or unusual whitespace is kept as written instead of becoming a broken jump host (for example `ssh -W %h:%p $BASTION` no longer becomes a jump host named `$BASTION`).
- Import: importing into a new group no longer creates an empty group when no host lands in it.
- Import: `known_hosts` lines whose key cannot be read are skipped with a warning instead of being imported and later causing a false "host key changed" warning.
- ⌘F no longer moves focus out of an open editor, key sheet or import dialog, or switches the pane behind it.
- After deleting a key or a saved host key, focus moves to the next row instead of being lost.
- Deleting the last host or group in a list no longer loses keyboard focus: it moves to the empty view's button or to the search field.
- Reconnect on a local terminal tab keeps focus in the terminal, so you can type at once.
- When the window regains focus, the lock screen keeps the field you were typing in (for example Confirm when creating a master password) instead of moving back to the first field.
- The passphrase sheet no longer asks for a "New passphrase": for a key with a saved passphrase it says that only the key's current passphrase is accepted and the key file is not re-encrypted.
- The Import button reads "Scanning…" during a rescan instead of "Importing…".
- Import: if the scan run again after an expired import fails, its error is shown, the old preview is cleared and focus stays in the dialog.
- Unlocking an encrypted key with a slow key derivation no longer ends in a "timed out while authenticating" error when the passphrase is right.
- Import no longer stores hosts whose first ProxyJump hosts lead back in a loop (for example `a` via `b` and `b` via `a`): the preview warns "jump hosts form a loop", and those hosts and every host that jumps through them are skipped. A later jump host in a ProxyJump list may still name a host already in the route.
- Enter and Escape that confirm or cancel an input method composition no longer act on their own anywhere: they do not move to the next match or close the find bar, connect or clear the search in Hosts, clear the Known Hosts search, answer a question card or close a dialog, editor or error card. On macOS this also covers the key that ends the composition.
- While a key import, a passphrase save or a config import is running, the passphrase field, the "Save passphrase in vault" box, the import checkboxes, All/None and the new group name are disabled, so changes that would be ignored can no longer be made.
- Enter or Space typed ahead no longer presses Retry the moment a connection error card appears.
- The same guard now also covers switching to a tab that shows an error card, a prompt card or the bar shown after the session ends ("Exited with code N", "Disconnected: …" or "Process exited"): Enter or Space pressed right after the switch no longer presses Retry, Reconnect, Save as Host, Close or "Add and Connect".
- A held Enter or Space never presses a button on a connection error card, a question card or the bar shown after the session ends, however long it is held: for example, Enter held in the terminal no longer presses Reconnect when the session drops. A held Escape closes one card, dialog or drawer, not the next ones behind it, and does not reach the terminal or search field that gets focus after it.
- `Match !final` and `Match !canonical` blocks in the SSH config are now applied on import, as OpenSSH does, instead of being skipped with a "not evaluated" warning.
- Unlocking the vault restarts the same guard for the card or bar of the tab in front, so Enter or Space typed right after unlocking no longer presses one of its buttons.
- An editor with a Port or Keepalive value that is not valid now asks "Discard changes?" before closing instead of dropping the typed value.
- Deleting a saved host key no longer promises a prompt on the next connection: for an ordinary entry it says TermPort will ask before trusting the key again; for a revoked entry it says only that deleting it lifts the revocation.
- Password-change prompts from the server (current password, new password) are shown as the server's own questions instead of repeated "wrong password" cards, and no password is saved after such a change.
- When a server does not answer the password in time (it may be slow, unreachable, or require a password change), the connection fails with an error that says so instead of a plain timeout.
- A key whose private part does not match its stored public key is skipped with a notice saying so, instead of a bare authentication failure.
- Import: a slower, older scan of `~/.ssh` can no longer replace the result of a newer one.
- When, while TermPort is unlocked, the vault file is overwritten in place from outside TermPort (for example restored from a copy with another master password, or overwritten with another vault), TermPort locks as with Lock and shows the lock screen the next time it reads or saves the vault, instead of staying open and failing every action with "vault is damaged". If the vault file is instead replaced by a new file (renamed over, moved or deleted), TermPort reports the vault as unavailable and offers only Quit until it is restarted.
- In the host and group editors, after Change on a saved password, an empty field shows "keeps the saved password", which is what Save does, also when no password is inherited from a group; before, it showed "from group …" or no hint.
- The ⋯ button of a Known Hosts row is announced to VoiceOver as "More actions for …", as it only opens a menu.
- When Change Master Password fails for a reason other than a wrong current password (for example the vault cannot be written), focus returns to the Current field instead of being lost.
- View ▸ Bigger and Smaller (⌘= and ⌘−) no longer need extra presses to come back after the font size has reached its limit: the first press the other way changes the size.
- Import: when an encrypted key's `.pub` file claims the fingerprint of a key in `~/.ssh` that can be checked from its private part, only the checked key is imported, if it is selected; the encrypted key is skipped even when it alone is selected, and the import preview warns about it ("its .pub matches <file>; the encrypted key was not checked against it and is not imported"). A key already stored in the vault keeps its id when imported again, so an encrypted key imported earlier from a mismatched `.pub` stays as it is: delete it in Keys before importing again.
- A dialog underneath another one no longer takes keyboard focus from it: neither when it opens, nor when an import scan or key import finishes in the background, nor when it moves focus back to its field after an error; when Settings or About closes over the lock screen, the Reset dialog gets keyboard focus back.
- The key sheet and the Import from ~/.ssh dialog keep keyboard focus after an error instead of losing it; after a failed save in the host or group editor, keyboard focus returns to the form.
- When Reset TermPort fails, typing goes back to the RESET field.
- A window no longer shows itself unlocked when the vault was locked again a moment after unlocking.
- Pasting `user@host:port` into the host editor's Address field replaces it with the parsed address (and fills in the username and port) only when the field is empty or fully selected; otherwise the text is pasted as usual.
- After you answer an SSH question, the tab shows a spinner while TermPort waits for the server, instead of the dot that means a question waits for you.
- Holding ⌘D on the Hosts view no longer makes a chain of copies: it duplicates the host once. Holding Enter in the host list or the search field no longer opens groups and hosts one after another: it opens the group or connects the host once. After Duplicate, the selection and keyboard focus move to the copy instead of briefly jumping to the first row.
- An address copied with Copy Address (such as `[web]:2222`) can now be used for quick connect in the Hosts search, in the Known Hosts search and when pasted into Address.
- A keyboard-interactive login that waits on a second factor, such as a push approval on the phone, now has up to 2 minutes after each answer, such as the password or a one-time code, instead of 30 seconds; when the server stays silent, the error says it may be waiting on a second factor.
- A new vault no longer leaves its first write in `vault.db-wal`.
- With regex search on and an invalid pattern (such as `(`), Enter, ⇧Enter, the ‹ › buttons and ⌘G/⇧⌘G in the find bar no longer raise an error; the bar keeps showing No results.
- Closing Settings, About or Change Master Password while the find bar is open returns the cursor to the find field (without selecting its text); before, typed keys went nowhere until you clicked.
- Import: a jump host written with a user or port in `ProxyJump` (for example `ProxyJump bob@bastion`), or one whose name only a `Host` pattern matches, keeps its `HostKeyAlias` and `ServerAliveInterval`; before, its host key was checked under the wrong name and the default keepalive was used.
- When saving a changed host key or importing from `~/.ssh` fails while writing the vault (for example the disk is full), nothing is saved; before, the old host key could be deleted without the new one being saved, or the hosts imported without their host keys.

## 26.10.16 build 3

Stage 2: SSH basics.

### Added
- **SSH sessions in tabs.** A host opens in its own tab. While it connects, a card shows the step (connecting, exchanging keys, authenticating, starting the shell) and a Cancel button. On an error the card offers Retry and Close, and Edit Host for a saved host. When the remote shell exits with code 0 the tab closes; otherwise a bar shows the exit code or "Disconnected: <reason>" with Reconnect and Close. Tab context menu: Reconnect, Duplicate, Edit Host (Save as Host… for a quick-connect tab), Close. Tab marks: a spinner while connecting, a dot while a question waits for you, red on error, grey after the session ends.
- **Hosts and groups.** The Hosts view (⌘1 or ⇧⌘H) lists groups and hosts with breadcrumbs. Search finds hosts in all groups. Keyboard: arrows, Enter connects or opens a group, ⌘I edits, ⌘D duplicates, ⌘⌫ deletes, ⌘↑ goes to the parent group; also double-click and context menus. Shell ▸ New Host… (⌘N) opens the host editor in the current group from any view. Groups nest; a host takes username, port, password, keys, jump hosts and keepalive from its groups unless it sets its own. The editor shows where each inherited value comes from, with Override and Reset to inherited.
- **Jump hosts:** chains of up to 8 hops including the target, built by TermPort itself without an external `ssh`. Host cards and the editor show the route ("via bastion").
- **Authentication:** keys from the vault (the passphrase is asked only after the server accepts the key), keyboard-interactive and password. A password can be saved on a host or on a group; the prompt says where it will be saved. When no username is set, TermPort asks for one.
- **Quick connect:** type `user@host:port` in the search field and press Enter. It offers no keys (none from the vault, from `ssh-agent` or from the key files in `~/.ssh`): it signs in with keyboard-interactive or a password and saves only the host key. "Save as Host" (on the bar after the session ends or in the tab's context menu) opens the host editor with the address, and the port and username if you typed them, filled in; pick a key there to sign in with it.
- **Known hosts** in the vault. An unknown key asks Cancel / Add and Connect. A changed key shows a red warning: Cancel is the default, and Replace and Connect works only with a click. `@revoked` keys are refused. The Known Hosts pane lists, searches and deletes saved keys.
- **Keys:** import by paste, file picker or drag and drop; generate Ed25519, ECDSA P-256 or RSA 4096; rename; save or clear the passphrase stored in the vault (the key itself is not re-encrypted); copy the public key; delete.
- **Import from ~/.ssh** (Shell → Import from ~/.ssh…): hosts from `config` (with `Include` and the `Match` blocks that can be decided without running commands), private keys and `known_hosts`. A preview lets you pick what to import and into which group. Files in ~/.ssh are only read.
- **Encrypted vault with a master password** (at least 8 characters). Hosts, groups, keys, passwords and known hosts are stored encrypted. Lock Vault: ⇧⌘L. Change Master Password… re-encrypts the vault with a new key. "Forgot password? Reset TermPort…" deletes the vault after you type RESET; files in ~/.ssh are not changed.
- **Lock:** while locked the window shows only the lock screen. Running sessions keep going, but typing into them is blocked until you unlock.
- **Delete confirmations** for hosts, groups, keys and known hosts say what else is affected (for a key: how many hosts and groups use it). Empty lists show what to do next.
- **Edit menu: Undo, Redo and Cut** for text fields.

### Changed
- **TermPort opens on the Hosts view after unlock.** ⌘T still opens a local terminal, but only once the vault is unlocked (Touch ID unlock comes in stage 3).
- **⌘1 is Hosts;** ⌘2…⌘8 switch to terminal tabs 1…7, ⌘9 to the last one.
- **Stricter content security policy** for the window.
- **No leading zeros in the version date:** `27.1.6 build 40`, not `27.01.06 build 40`; the same in git tags (`v27.1.6.build.40`). About TermPort shows the version this way too.

### Fixed
- **`scripts/version.sh set` with an invalid version no longer writes garbage** into `Cargo.toml` and `package.json`; it stops with an error and changes nothing.
- **Closing a local tab while its shell prints a lot of output (for example `yes` or `cat` of a large file) now ends the shell.** In 26.10.15 build 2 the shell and the running command stayed behind until TermPort quit.

## 26.10.15 build 2

Stage 1: local terminal.

### Added
- **Local terminal in tabs.** Each tab runs your login shell on the computer. New tab: ⌘T or the + button; close: ⌘W or a middle click; switch: ⌘1…⌘9 (⌘9 is the last tab), ⌃Tab / ⌃⇧Tab, ⇧⌘[ / ⇧⌘]. The tab title follows the terminal title; a dot marks new output in a background tab. When the shell exits normally the tab closes; otherwise it stays open and shows the exit code.
- **Themes, Homebrew by default** (green on black), plus System (follows the macOS appearance), Light, Dark, Solarized Light and Solarized Dark. The tab bar and the rest of the window follow the theme colors.
- **Settings (⌘,):** theme, font, size, line height, cursor shape and blinking, scrollback length, Option as Meta. Only changed values are stored, so a new default reaches every setting you never touched.
- **Font size from the keyboard:** ⌘= bigger, ⌘− smaller, ⌘0 actual size.
- **Search in the terminal (⌘F):** next and previous match with Enter / ⇧Enter or ⌘G / ⇧⌘G, match case, regular expressions, match counter.
- **Copy and paste:** ⌘C, ⌘V, Select All (⌘A), Clear Scrollback (⌘K), and the same in the right-click menu.
- **Drag and drop:** files dropped from Finder are pasted as shell-quoted paths.
- **Links:** ⌘-click opens a URL in the browser.
- **The window remembers its size and position**, and whether it was maximized or in full screen.
- **About TermPort** shows the version.
- **Flow control:** when a command prints a lot, the shell waits until the terminal has drawn the output.

### Changed
- **Version format is `YY.MM.DD build N`** (was `YY.MM.DD-N`). N grows by one with every build and never resets, also across days. Git tags: `vYY.MM.DD.build.N`.

## 26.10.15 build 1

Stage 0: skeleton.

### Added
- Cargo workspace; a Tauri 2 + Svelte app that opens a window.
- `scripts/version.sh` and a local macOS build (`scripts/build-mac.sh`): ad-hoc signed `.app` and `.dmg`.
