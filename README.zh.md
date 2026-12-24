# TermiPort

TermiPort 是一款支持 **macOS、Windows、Linux、Android、iPhone 和 iPad** 的终端与 SSH 客户端。主机、密钥和连接设置保存在设备上的加密保险库中。你可以按需开启端到端加密同步。

[![通过 F-Droid 安装 TermiPort](https://fdroid.gitlab.io/artwork/badge/get-it-on.png)](https://fdroid.termiport.com/zh/)

**Android** · 点击按钮或扫描二维码[添加 TermiPort 软件源](https://fdroid.termiport.com/zh/)，然后在 F-Droid 中搜索 TermiPort，即可安装应用并接收更新。

[官网](https://termiport.com/zh/) · [使用文档](https://termiport.com/zh/docs/) · [版本历史](CHANGELOG.zh.md) · [English](README.md) · [Русский](README.ru.md)

## 参与 TermiPort 测试

**积极参与测试的用户可终身免费使用 TermiPort 的全部功能，不受限制。**

请定期试用新版本，反馈你使用的设备、测试内容和实际结果。即使没有发现问题，测试报告也很有价值。仅报名不会获得这项权益。

我们欢迎所有平台的测试者，尤其是 iPhone 和 iPad 用户。可以尝试通过 SSH 连接测试服务器、用 SFTP 传输文件，或在多台主机上运行命令片段。也欢迎告诉我们哪些操作不够直观。

请优先通过 [GitHub Issues](https://github.com/yukh975/termiport/issues) 申请参与测试、分享结果或报告问题。如需私下联系或不使用 GitHub，请使用[反馈表单](https://termiport.com/zh/feedback/?topic=testing)。请勿公开密码、私钥或服务器地址。

## 下载

从 [GitHub Releases](https://github.com/yukh975/termiport/releases/latest) 或[官网下载页](https://termiport.com/zh/#download)获取最新版本。

- **macOS 13.3 及以上版本** — 提供适用于 Apple 芯片和 Intel 处理器的 DMG。
- **Windows** — 适用于 Windows 10 1709 及以上版本和 Windows 11 的 64 位安装程序。
- **Linux x86_64** — Debian 和 Ubuntu 使用 DEB，ALT p11 和 Sisyphus 使用 RPM，其他发行版可使用 AppImage。
- **Android 9 及以上版本** — arm64 APK。指纹解锁需要 Android 12 或更高版本。
- **iOS 和 iPadOS 16 及以上版本** — 未签名的 IPA **仅供测试**，可能不稳定。[使用 AltStore Classic 或 Sideloadly 安装和更新](https://termiport.com/zh/docs/install.html#ios)。

[安装与首次连接](https://termiport.com/zh/docs/install.html) · [在线版本历史](https://termiport.com/zh/changelog/)

## 功能

- SSH 主机和分组管理、密钥、跳板机、已知主机和断线重连。
- [远程桌面](https://termiport.com/zh/docs/hosts.html#remote-desktop)：通过个人配置在标签页中使用 RDP 和 VNC，支持触控与键盘输入。
- 支持文件密钥、使用 Touch ID 的安全隔区密钥和 FIDO2 安全密钥。
- 通过内置 SSH 代理转发密钥。
- 本地、远程和动态端口转发（SOCKS）。
- SFTP 传输队列，以及通过 Android 系统选择器或 iOS“文件”应用选择的文件夹。
- 本地终端和串口连接，包括 Android USB-OTG 串口。
- [Teams](https://termiport.com/zh/docs/portal.html#teams) — 组织成员可以共享 SSH 主机和命令片段。成员可以使用自己的凭据或组织共享的授权连接。
- 自动化：在本地为 SSH 命令片段设置定时任务并查看运行记录。
- 基础设施监控：通过 TCP 检查直连 SSH 主机的可用性，查看状态历史和变更通知。
- Teams 工作区搜索：查找共享文件夹、主机、命令片段和用户组。
- 保存命令片段并在选定的 SSH 主机上运行。
- 从 OpenSSH、PuTTY、KiTTY、SecureCRT、MobaXterm、mRemoteNG、WinSCP、Tabby 和 CSV 导入。macOS 还支持从 Termius 导入。
- 端到端加密同步，可[自行部署服务器和门户](https://termiport.com/zh/docs/server.html)。

## 安全与同步

本地保险库使用密码或密钥解锁。也可以在 **Settings → Security** 中为当前设备开启自动解锁。

开启同步后，记录会在离开设备前加密。加密密钥只保存在你的设备上，保护保险库中已保存的主机名、登录名、私钥与设备名称。新设备通过账户密码登录后即可同步。若已开启双重认证，还需使用身份验证器或 FIDO2 安全密钥。创建账户时，恢复码只显示一次，请妥善保管。

## 账户门户

在手机和平板电脑上，从主菜单打开 **Sync**。在电脑上，选择 **Settings → Sync**。在已连接的设备上选择 **Account portal → Get sign-in code**，然后在[官方门户](https://portal.termiport.com/?lang=zh)或自托管服务器提供的 HTTPS 地址输入一次性验证码。你可以管理账户、设备、安全设置和浏览器会话。需要确认请求时，在生成验证码的设备上选择 **Refresh Access**，核对后再确认。

服务器管理员可查看账户概况并结束浏览器会话。所有者管理成员，组织管理员管理工程师和操作员。成员可以查看所属组织和自己的角色。在权限范围内，可在门户中筛选组织成员和审计事件，并将筛选后的事件导出为 JSON Lines。

使用 Enterprise 时，组织所有者可逐次审批 SSH 证书签发，并通过已登记的 Linux 网关管理交互式会话。自托管部署可使用 LDAP、Active Directory 或 OpenID Connect 验证组织访问权限。[Enterprise 访问与录制](https://termiport.com/zh/docs/enterprise.html) · [常见问题](https://termiport.com/zh/docs/faq.html)

## 临时免费访问

官方同步服务器已启用临时免费模式。账户可以同步任意数量的设备，使用 Teams 和 Enterprise，并在门户中创建组织，无需许可证。设备和访问权限的撤销、组织角色以及资源权限仍然有效。自托管服务器的管理员可以在门户中启用免费模式，也可以手动恢复标准许可证限制。恢复限制后，没有有效许可证的组织会暂停使用。

## 许可证

采用标准限制时，管理组织需要有效的签名 Team 或 Enterprise 许可证，同步则遵循以下规则。

- 每个账户可免费同步最多 3 台活跃设备。已撤销的设备不计入限额。
- 个人许可证可提高设备上限。许可证绑定账户邮箱，可在任意 TermiPort 服务器上使用。
- 在 **Settings → License → Install License…** 中安装许可证。
- 许可证可以限时或永久有效。限时许可证到期后有 14 天宽限期，随后恢复免费额度。最早注册的设备保留完整同步功能，其余设备转为只读。已有数据不会被删除。

## 更新

macOS、Windows 和直接下载的 Android 构建会在启动时检查已签名的更新，也可以选择 **Check for Updates…** 手动检查。通过 F-Droid 安装的版本请在 F-Droid 中更新。ALT Linux 用户应使用对应分支的软件源或 RPM。其他 Linux 发行版可通过包管理器更新，或下载新版 DEB 或 AppImage。iPhone 和 iPad 用户请使用新版 IPA 和原来的签名方式。

## 反馈问题

请在 [GitHub Issues](https://github.com/yukh975/termiport/issues) 中注明 TermiPort 版本、操作系统和复现步骤。

---

© 2026 Yuriy Khachaturian。保留所有权利。

## 其他项目

- [汇率换算器](https://f-droid.org/packages/net.yukh.currency/)
- [Twinbox](https://twinbox.yukh.net/zh/)
