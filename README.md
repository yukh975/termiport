# TermiPort

TermiPort is a terminal and SSH client for **macOS, Windows, Linux, Android, iPhone, and iPad**.
It stores hosts, keys, and connection settings in an encrypted vault on your
device. End-to-end encrypted sync is optional.

[![Get TermiPort via F-Droid](https://fdroid.gitlab.io/artwork/badge/get-it-on.png)](https://fdroid.termiport.com/en/)

**Android** · [Add the TermiPort repository](https://fdroid.termiport.com/en/) using the button or QR code. Then search for TermiPort in F-Droid to install it and receive updates.

[Website](https://termiport.com/) · [Documentation](https://termiport.com/docs/) · [Версия на русском](README.ru.md) · [简体中文](README.zh.md)

## Help test TermiPort

**Active testers get free, lifetime access to every TermiPort feature, with no restrictions.**

To qualify, regularly try new releases and share specific feedback on what you tested and how it went. Signing up alone does not qualify. Reports of successful tests are welcome, too.

We welcome testers on every platform, especially iPhone and iPad. Try connecting to a test server over SSH, transferring a file with SFTP, or running a snippet. Tell us what worked and where you got stuck.

[GitHub Issues](https://github.com/yukh975/termiport/issues) is the best place to volunteer, share test results or report bugs. For private questions or if you don’t use GitHub, use the [feedback form](https://termiport.com/feedback/?topic=testing). Never publish passwords, private keys or server addresses.

## Download

Get the latest installer from [GitHub Releases](https://github.com/yukh975/termiport/releases/latest)
or the [download page](https://termiport.com/#download).

- **macOS 13.3 or later** — DMG for Apple silicon or Intel.
- **Windows** — 64-bit installer for Windows 10 (1709 or later) and Windows 11.
- **Linux x86_64** — DEB for Debian and Ubuntu, RPM for ALT p11 and Sisyphus, or AppImage.
- **Android 9 or later** — arm64 APK. Fingerprint unlock requires Android 12 or later.
- **iOS and iPadOS 16 or later** — unsigned IPA **for testing**. This build may be unstable. [Install and update using AltStore Classic or Sideloadly](https://termiport.com/docs/install.html#ios).

[Installation and first connection](https://termiport.com/docs/install.html) · [Release notes](https://termiport.com/changelog/)

## Features

- SSH: hosts, groups, keys, jump hosts, known hosts, automatic reconnect
- [Remote desktops](https://termiport.com/docs/hosts.html#remote-desktop) — personal profiles for RDP and VNC sessions in tabs, with touch and keyboard input.
- Keys: file keys, Secure Enclave keys with Touch ID, FIDO2 security keys
- Agent forwarding through a built-in agent
- Port forwarding: local, remote, dynamic (SOCKS)
- SFTP with a transfer queue and support for folders selected through Android’s system picker or Files on iOS
- Local terminal and serial connections, including USB-OTG serial on Android
- [Teams](https://termiport.com/docs/portal.html#teams) — Share SSH hosts and snippets with members of your organization. Members can connect using personal credentials or with access shared by the organization.
- Automation — Schedule SSH snippets locally and review run history.
- Infrastructure monitoring — Check TCP availability for direct SSH hosts and view status history and change notifications.
- Teams workspace search — Find shared folders, hosts, snippets and user groups.
- Snippets for saving commands and running them on selected SSH hosts
- Import from OpenSSH, PuTTY, KiTTY, SecureCRT, MobaXterm, mRemoteNG, WinSCP, Tabby, CSV, and Termius on macOS
- End-to-end encrypted sync, with an option to host your own sync server

## Security and sync

- The local vault is encrypted. Unlock it with your configured password or key.
  You can enable automatic unlock on a device under **Settings → Security**.
- Sync is optional. Records leave the computer encrypted with a key that only
  your devices hold. This protects the saved hostnames, logins, private
  keys and device names in the vault.
- A new device needs only the account password and the second factor, if
  it is on (an authenticator app or a FIDO2 key), and syncs at once.
- A recovery code is shown once when the account is created. Keep it for
  emergencies.

## Account portal

On phones and tablets, open **Sync** from the main menu. On a computer, open **Settings → Sync**. If your sync server has enabled the built-in portal, open **Account portal → Get sign-in code** on a connected device. Enter the single-use code at the [official portal](https://portal.termiport.com/) or the HTTPS address shown by your self-hosted server. The portal shows your account, devices, security and browser sessions. To confirm a request, select **Refresh Access** in the app on the device that issued the code, then review it.

Server administrators can view account summaries and request an end to an account’s browser sessions. Owners manage membership, organization administrators manage engineers and operators, and those members can view their organization and role. In the portal you can filter organization members and audit events and export audit results as JSON Lines, according to your role.

With Enterprise, owners can approve one SSH certificate at a time and manage interactive sessions through an enrolled Linux gateway. Self-hosted deployments can authorize organization access through LDAP, Active Directory or OpenID Connect. [Enterprise access and recording](https://termiport.com/docs/enterprise.html) · [FAQ](https://termiport.com/docs/faq.html)

## Temporary free access

The official sync server has temporary free access enabled. Accounts can sync unlimited devices, use Teams and Enterprise, and create organizations in the portal without a license. Device and access revocations, organization roles and resource permissions still apply. Administrators of self-hosted servers can enable free access and manually restore standard license limits in the portal. Restoring limits suspends organizations that lack a valid license.

## Licenses

With standard limits enabled, managing an organization requires an active signed Team or Enterprise license, and the following limits apply to sync.

- Sync is free for up to 3 active devices per account. Revoked devices do
  not count.
- A license raises the device limit. It belongs to the account's email, not
  to a server, and works on any TermiPort server.
- Install it in **Settings ▸ License ▸ Install License…**.
- A license is valid until its end date or perpetual. An expired license
  keeps working for 14 days. After that the free limit applies again: the
  account's oldest devices keep full sync, the others become read-only.
  Nothing is deleted.

## Updates

On macOS, Windows, and direct-download Android builds, TermiPort checks for signed updates at launch and through **Check for Updates…**. Use F-Droid to update an F-Droid installation. On ALT Linux, use the package repository or RPM for your branch. On other Linux distributions, use your package manager or download the new DEB or AppImage. On iPhone and iPad, use the latest IPA and your existing signing method.

## Report a bug

Use [GitHub Issues](https://github.com/yukh975/termiport/issues) and include your
TermiPort version, operating system, and steps to reproduce the problem.

---

© 2026 Yuriy Khachaturian. All rights reserved.

## Other projects

- [Currency Converter](https://f-droid.org/packages/net.yukh.currency/)
- [Twinbox](https://twinbox.yukh.net/)
