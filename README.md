# dsh-tabs for Android

English | [中文](#中文)

A phone client for **DeepSeek Harness (DSH)** instances running on *other* machines,
reached over SSH. One in-process SSH session per machine, one WebView per machine,
and a tab bar that keeps several of them open at once.

**It does not run a Harness.** There is no local tab, no embedded Node, and no `dsh`
on the device. Every tab is a machine somewhere else — which is also why this client
is simpler than the desktop one rather than a port of it.

---

## Quick start

1. **On the far machine:** an SSH server running, and `dsh` on `PATH` installed with
   Node. The packaged Desktop application does *not* count: it ships its Harness
   inside `app.asar` and installs no `dsh` command.
2. **On the phone:** install the app, tap **`+`**, fill in host, user and — until the
   app's key is on that machine — a password. (A machine that refuses the app's key
   asks for its password instead of failing outright.)
3. **Tap the tab** to select it, then press **Connect** in the panel. The Harness's web
   interface opens in the tab. Tapping a tab never dials out on its own.

Do that once per machine and the tab bar remembers them.

## What it does

Per machine, over a single SSH connection:

1. Runs `dsh web --no-open --port 0` on the far side, so the *remote* OS picks a free
   port and a connect can never collide with a server someone started by hand.
2. Reads the port and session token back off the readiness line it prints.
3. Forwards a loopback port on the phone to that remote port and points a WebView at
   it.

The token is a one-time entry ticket: the server answers with a signed cookie and a
redirect, so every later reload uses the cookie rather than the URL.

## Features

| | |
| --- | --- |
| **Several machines at once** | A tab per machine, each with its own SSH session, WebView and conversation. Switching tabs changes visibility and nothing else — the page is never reloaded, so a conversation is still there when you come back. **Connecting is the CONNECT button's job**: a tap on a tab selects it and never dials out. |
| **No Harness on the phone** | Nothing is installed on the target machine and nothing runs locally. The app starts the far side's own `dsh web` and forwards its port. |
| **SSH key, or a password** | Generate the app's key once and paste one line into `authorized_keys`, or use a password for a one-off connection. A machine that **refuses** the key asks for its password instead — the key is one key for every machine, so this is what keeps a host it was never pasted into reachable. A password is never stored: it is held for this run only. |
| **One machine, several addresses** | Keep a LAN address and a Tailscale address for the same machine. **Auto** probes the SSH port of each and prefers a reachable LAN address, falling back to the overlay; picking an exact address in the dialog writes it to the device book and it stays until you change it. The Harness connect, `Stop host` and the host-key pin all use the same device, not the address. The device form takes the list as **one address per line** (the first is primary), and says so in a caption with an **Add another address** action and an example in the field — a text box that looks finished after the first address is a rule nobody finds. |
| **Host keys are pinned** | Trust on first use, then verified on every later connect. A changed host key is refused, and you are told, rather than silently accepted. |
| **Teardown that reaps** | Closing a tab stops the remote `dsh web` on the far side instead of leaving it holding the machine's resources. |
| **Survives leaving the app** | A foreground service keeps the connection alive while you are in another app. |
| **A host that outlives the connection** | Tick **Persistent host** on a machine and its Harness keeps running when the tab closes, the app is killed or the network drops — the next connection adopts that same process instead of starting a second one, so every Session in that DSH home is the one you left. **Stop host** in the machine's dialog is the only control that ends it. |
| **A terminal per machine** | Long-press a machine → **Terminal** opens an interactive shell over SSH: its own ssh session on a real pty, sized to the window, with `Ctrl`, `Esc`, `Tab`, arrows, copy and paste in a key bar because a soft keyboard has none of them. The agents the desktop client offers — **pi** and **opencode** — are buttons here too, run on the *connected* machine because the phone cannot run them. Closing the terminal ends only the shell; the Harness connection and its Sessions are untouched. |
| **Survives a window resize** | Split screen, freeform and a folding device resize the window in place; if an OEM recreates the window instead, the new window adopts the live session — the page reloads, the connection does not drop. |
| **Automatic reconnect** | If the remote server goes away — a plugin edit restarts it, for instance — the tab says so and reconnects on its own, within a bounded number of attempts. |
| **A readable failure** | A connect that fails shows the far side's own words, not just "connection failed". |
| **Follows the system theme** | The shell is light or dark with the system setting, from `values/` and `values-night/` palettes. The two files are held to the same colour names and to contrast floors on the build machine (`ThemePaletteTest`), because a colour that is unreadable in one mode builds, renders and ships. The Harness UI behind the shell has its own theme and is unaffected — a light shell can hold a dark page. |

## Requirements

**The machine you connect to:** an SSH server, and `dsh` on `PATH` installed with
Node. That is all — the app installs nothing there.

**The phone:** Android 14 (API 34) or newer. The floor is cryptography rather than
fashion: Ed25519 host keys and XDH key exchange are the modern defaults, and the
platform only gained both at API 33. Raising the floor is what lets the app carry no
crypto library of its own.

## Install

**From a release.** Download `dsh-tabs-android-<version>.apk` from
[Releases](https://github.com/OahzOb/dsh-tabs-android/releases) and install it. The
release notes carry the SHA-256 of what was published.

It is signed with the maintainer's own key, so it **cannot be installed over a build
from anyone else** — Android identifies an app by its signing key, and a mismatch is
`INSTALL_FAILED_UPDATE_INCOMPATIBLE`. Uninstall the old one first, which takes the
device book and the app's SSH key with it.

If `adb install` reports `INSTALL_FAILED_USER_RESTRICTED` on a Xiaomi device, that is
MIUI blocking the *streamed* install path only; pushing the APK and installing from
the device works.

**From source.** You need JDK 17, the Android SDK with platform 36, and `adb`.
Gradle comes with the wrapper:

```
.\gradlew.bat assembleRelease
adb install -r app\build\outputs\apk\release\app-release.apk
```

Building it yourself means signing it with your own key, which is the right thing to
do if you intend to keep it. See "Building" and "Signing" below.

### Updates

Versions from `0.2.0` check GitHub Releases once a day at launch, and the sync control
in the tab bar checks immediately. A newer release is offered with its notes; the APK
is downloaded only when **Download** is tapped, its SHA-256 (when the release reports
one) and signing certificate are checked against this install, and Android's own
installer asks for confirmation.

**A release's notes are bilingual, and the dialog knows it.** Releases carry an English
half and a Chinese half in one body; the offer shows the half that matches the device's
language, and when both are present the other language is one tap away on the button
row. From `0.2.11`; before it the body was printed verbatim — English first, with the
Chinese half usually beyond the dialog's 4 000-character cut — and there was no switch.

**A downloaded APK is kept until it is installed**, and the offer knows it: a release
that was downloaded and then dismissed at the installer is offered again as
**Install** — the file is re-verified against this install's signature instead of being
fetched a second time. It is deleted when a fresh download supersedes it, or when a
check says this build is already the latest, so the cache holds at most the one release
being offered. Dismissing the installer once used to cost the whole 18 MB again on the
next check; from `0.2.4` it does not.

The check is a plain unauthenticated GET to GitHub's public release API — and, when
that is refused, to the release page itself. Neither sends device, book or session
data; what is downloaded is trusted through GitHub over HTTPS and the APK's signature,
which is the same key that signed the installed app. Android still shows its own
"install unknown apps" permission the first time.

**The API's unauthenticated quota is 60 requests an hour per network address**, and an
address is not a phone: everything behind the same carrier NAT, office NAT or shared
proxy spends it together. A `403` there is a spent quota, not an outage, and a check
that stops at it reports "GitHub answered HTTP 403" with no way to tell the operator
which of the two it was. From `0.2.6` the updater asks the release page instead: where
`/releases/latest` redirects names the tag, the release page's asset list names the APK
and its SHA-256, and the releases feed carries the notes — none of the three spend the
API's quota. Only when both channels fail does it report a failure, and then it reports
both answers, because a `403` and a timeout together say which side of the network
broke.

**The first update has to be installed by hand** if the version already on the phone
predates `0.2.0`: that build is the one without the updater.

### The 403 that was a quota, not an outage

On 2026-11-26 the tablet's check answered exactly `GitHub answered HTTP 403`. A `403`
from that API is, in practice, the unauthenticated quota **spent** — 60 requests an
hour per network address — and the address a phone sits behind is usually shared:
carrier NAT, a proxy exit sold to many, an office network. The app had one channel, so
it had nothing to add and nothing to fall back on, and the operator could not tell a
spent quota from GitHub being down.

The second channel was measured the same day, on the build machine through the local
proxy: the redirect named `v0.2.5`, the asset fragment's `sha256` equalled the API's
for the same release, and the feed returned its 7,597 characters of notes. The failure
text now carries GitHub's own sentence — including the address it saw — and, when the
quota is the cause, the time it resets. When both channels fail it carries both
answers, because a `403` and a timeout together say which side of the network broke.

## Using it

- **`+`** adds a machine. It needs at least one address (one per line; the first is
  the primary one), an SSH user, and — until the app's key is on that machine — a
  password. Extra addresses can be labelled `Tailscale=<address>`; the **Auto**
  selector below the list tries a reachable LAN address first, and picking a
  specific address remembers it in the device book. A password is used for this
  run and is **never stored**; a wrong one is asked for again rather than retried.
- **SSH key…** in the same dialog generates the app's own key and shows the line to
  paste into that machine's `authorized_keys`. A machine that has it never asks for
  anything; a machine that **refuses** it — the key was never pasted there, or the
  username is wrong — asks for a password instead, because the app holds one key for
  every machine and rotating it to reach one host would break all the others.
- **Tap a tab** to select it; the panel's **Connect** starts the connection. A stray
  tap on a sleeping tab does not dial out.
- **Long-press a tab** to edit or remove the machine. It is also where **Disconnect**
  lives while a session is up: a tab has no buttons on it at all, so a tap aimed at one
  can only switch machines and never end a connection by accident. The tab stays after
  a disconnect, because it is a configured machine, not a transient view.
- **Long-press → Terminal** opens a shell on that machine, over the Harness page.
  `pi` and `opencode` type those commands on the **far** side, and a command the far
  side says it does not have is greyed out. **Web** goes back to the Harness page
  without ending the shell; **Close** ends the shell only. The key bar above the
  keyboard has `Ctrl` (it latches for the next key), `Esc`, `Tab`, arrows, **Copy**
  (the selection) and **Paste** (the clipboard) because a soft keyboard has none of them.

## Documentation

The rest of this file is the engineering record: why the architecture is what it is,
what was measured and how, and the failures that shaped it. It is long on purpose —
each section is a decision that cost something to learn.

| | |
| --- | --- |
| [Why the architecture is what it is](#why-the-architecture-is-what-it-is) | No embedded Node, one connection rather than two, the teardown contract |
| [Layout](#layout) | Every file and what owns it |
| [Building](#building) | The toolchain, the wrapper, the helper scripts, previews and the emulator |
| [Signing](#signing-and-why-a-debug-install-is-not-good-enough) | Why a debug install is a security hole, not a convenience |
| [The app's own SSH key](#the-apps-own-ssh-key) | Where it lives and what protects it |
| [Diagnosing a connection](#diagnosing-a-connection) | What to look at when it will not connect |
| [What was verified, and how](#what-was-verified-and-how) | The verification table |
| [The connect attempt that nobody owned](#the-connect-attempt-that-nobody-owned) | The session a cancelled connect used to leak, and why the activity owns its sessions |
| [Split screen](#split-screen-and-the-session-that-outlived-the-window) | What did not cause the disconnect, and what now survives a recreate |
| [Known gaps](#known-gaps) | What it does not do yet |

---

<a id="中文"></a>
# dsh-tabs 安卓端（中文）

[English](#dsh-tabs-for-android) | 中文

在手机上连接**其它机器**上运行的 **DeepSeek Harness (DSH)**，走 SSH。每台机器一条
进程内 SSH 会话、一个 WebView，标签栏可以同时开着好几台。

**它本身不跑 Harness。** 没有本地标签页，不内嵌 Node，设备上也没有 `dsh`。每个标签页
都是别处的机器 —— 这也是它比桌面端简单、而不是桌面端的移植版的原因。

---

## 快速开始

1. **目标机器**：跑着 SSH 服务，并且 `PATH` 上有用 Node 安装的 `dsh`。**打包的桌面应用
   不算** —— 它的 Harness 装在 `app.asar` 里，不提供 `dsh` 命令。
2. **手机**：装上应用，点 **`+`**，填主机、SSH 用户，以及密码（在把那台机器加上本应用的
   公钥之前需要）。
3. **点标签页**只是选中它，再按面板里的 **Connect** 连接；Harness 的网页界面会在标签里
   打开。点标签页本身不会拨号。

每台机器做一次，之后标签栏会记住它们。

## 它能做什么

针对每台机器，只走**一条** SSH 连接：

1. 在对端执行 `dsh web --no-open --port 0` —— 让**远端**系统自己挑一个空闲端口，所以
   绝不会和谁手动起的服务撞端口。
2. 从它打印的就绪行里读回端口和会话 token。
3. 把手机上的一个回环端口转发到那个远端端口，让 WebView 打开它。

token 是一次性的入场券：服务端回一个签名 cookie 并重定向，之后每次刷新都走 cookie 而不是
URL。

## 功能

| | |
| --- | --- |
| **多台机器同时开** | 每台机器一个标签页，各自独立的 SSH 会话、WebView 和对话。切标签只改可见性、不重新加载页面，所以切回来对话还在。 |
| **手机上不装任何东西** | 目标机器上不装东西，本地也不跑东西。应用只是启动对端自己的 `dsh web` 并转发端口。 |
| **密钥或密码** | 生成一次应用自己的密钥，把一行粘进 `authorized_keys`；或者用密码做一次性连接。密码**从不保存**。 |
| **一台机器多个地址** | 同一台机器可以同时保存局域网和 Tailscale 地址。Auto 会探测各自的 SSH 端口，优先选通的局域网地址，否则退回 overlay；在设备对话框里选定的地址会写进设备簿，直到你改回来。Harness 连接、Stop host 和主机密钥固定认的是同一台机器，不是某个地址。设备表单按**一行一个地址**填写（第一行是主地址），上面有固定说明、字段下方有 **Add another address** 动作和示例 —— 只看到一个填好的文本框，没人会发现还能写第二行。 |
| **主机密钥固定** | 首次信任，之后每次连接都校验。主机密钥变了会被拒绝并告知，而不是默默接受。 |
| **关得干净** | 关标签页会停掉远端的 `dsh web`，不会留下进程占着那台机器的资源。 |
| **切出去也不断** | 前台服务让连接在你用别的应用时保持存活。 |
| **每台机器一个终端** | 长按机器 → **Terminal**，开一个自己独立的 SSH 交互 shell（真 pty、跟随窗口大小）；`Ctrl`、`Esc`、`Tab`、方向键、复制粘贴在软键盘上方的一条键条里，因为软键盘没有这些键。桌面端本地终端提供的 **pi** / **opencode** 在这里也是按钮，但跑在**被连的那台机器**上 —— 手机跑不了它们。关终端只结束这个 shell，Harness 连接和它的会话不受影响。 |
| **分屏不重连** | 分屏、小窗、折叠设备只是改变窗口大小；即使 OEM 重建窗口，新窗口也会接管活着的连接 —— 页面会重新加载，但连接不断。 |
| **自动重连** | 远端服务消失时（比如改插件导致它重启），标签页会说原因并自行重连，重试次数有上限。 |
| **失败能读懂** | 连接失败会显示对端自己的原话，而不是只给一句"连接失败"。 |

## 环境要求

**被连的机器**：一个 SSH 服务，以及 `PATH` 上用 Node 安装的 `dsh`。就这些 —— 应用不在
那边装任何东西。

**手机**：Android 14（API 34）或更新。这个下限是密码学决定的，不是赶时髦：Ed25519 主机
密钥和 XDH 密钥交换是现在的默认值，而平台到 API 33 才同时具备两者。抬高下限正是这个应用
能不带自己的加密库的原因。

## 安装

**用 Release。** 从 [Releases](https://github.com/OahzOb/dsh-tabs-android/releases) 下载
APK 安装。

它用维护者自己的密钥签名，所以**无法覆盖安装别人的构建** —— Android 用签名密钥识别应用，
不匹配就会报 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`。得先卸载旧版，而卸载会一并带走设备簿和
应用自己的 SSH 密钥。

小米设备上如果 `adb install` 报 `INSTALL_FAILED_USER_RESTRICTED`，那只是 MIUI 挡了**流式
安装**这条路；先 push 再在设备上安装即可。

**从源码构建。** 需要 JDK 17、带 platform 36 的 Android SDK、以及 `adb`。Gradle 由 wrapper
自带：

```
.\gradlew.bat assembleRelease
adb install -r app\build\outputs\apk\release\app-release.apk
```

自己构建就是用你自己的密钥签名 —— 如果你打算长期用，这是正确的做法。细节见下面的
"Building" 与 "Signing"。

### 更新

从 `0.2.0` 起，应用启动时每天最多检查一次 GitHub Releases，标签栏里的同步按钮则立即检查。
发现新版本会先给出说明；只有点 **Download** 才会下载，下载后用 SHA-256（发布里报了才校验）
和签名证书与已安装版本比对，再交给 Android 系统安装器让用户确认。

**发布说明是双语的，更新对话框知道这一点。** 每次发布都带着英文和中文两半；对话框按设备语言
显示对应的一半，两种都有时另一门语言就在按钮行上、一次点击即可切换。`0.2.11` 起如此；在那
之前整个正文被原样打印 —— 先是英文，中文那半通常已经在对话框 4 000 字的截断之外 —— 也没有
切换按钮。

**下载好的 APK 会一直留着，直到它被安装**，而且检查时知道这件事：已经下载、但在安装器里被
取消的版本，下次会直接作为 **Install** 提供 —— 只会重新校验签名，不会再下载一遍。它会在
新的下载取代它、或者检查发现当前已是最新时被删除，所以缓存里最多只有正在被提供的这一个版本。
以前取消一次安装器，下次检查就要再花一次 18 MB；`0.2.4` 起不会了。

检查是一次不带凭据的 GitHub 公共 Release API GET；被拒绝时改问发布页本身。两者都不发送
设备、设备簿或会话数据；下载内容的信任来自 GitHub HTTPS 加 APK 签名，也就是给已安装版本
签名的那把密钥。Android 仍会在第一次安装时弹出"安装未知应用"的授权。

**API 的未认证配额是每小时每个网络地址 60 次**，而"地址"不是手机：同一个运营商 NAT、办公室
NAT 或共享代理后面的所有人一起花这个数字。那里的 `403` 是配额用尽，不是服务故障；而停在
`403` 上的检查只会报"GitHub answered HTTP 403"，操作者无从分辨是哪一种。从 `0.2.6` 起，
更新器改问发布页：`/releases/latest` 跳转到的地址给出标签，发布页的文件列表给出 APK 及其
SHA-256，releases feed 给出更新说明 —— 这三者都不花 API 的配额。只有两条路都失败才算失败，
而且会把两边的回答都报出来：一个 `403` 加一个超时，正好说明断在网络哪一侧。

**如果手机上已有的版本早于 `0.2.0`，第一次仍然要手动安装** —— 那个版本本身还没有更新器。

### 那次 403 是配额，不是故障

2026-11-26 平板的检查报的正是 `GitHub answered HTTP 403`。那个 API 的 `403` 实际上就是
未认证配额**用尽** —— 每小时每个网络地址 60 次 —— 而手机所在的地址通常是共享的：运营商
NAT、卖给很多人的代理出口、办公室网络。应用只有一条路，于是既没有第二句话可说，也没有
第二条路可走，操作者分辨不出"配额用尽"和"GitHub 挂了"。

第二条路当天就量过了，在构建机上通过本地代理：跳转给出 `v0.2.5`，文件列表里的 `sha256`
与 API 对同一版本给出的一致，feed 返回了它那 7,597 个字符的说明。现在错误信息带上 GitHub
自己的那句话 —— 包括它看到的地址 —— 以及配额是原因时的重置时间。两条路都失败时两条回答
都会带上：一个 `403` 加一个超时，正好说明断在网络哪一侧。

## 用法

- **`+`** 添加机器。需要主机、SSH 用户，以及密码（在那台机器上有本应用公钥之前）。密码只
  用于这次连接、**从不保存**；密码错了会重新询问而不是反复重试。
- 同一个对话框里的 **SSH key…** 生成应用自己的密钥，并给出要粘进那台机器
  `authorized_keys` 的那一行。机器有了它之后，连接就不再问任何东西。
- **点标签页**只是选中它；要用面板里的 **Connect** 才开始连接。误触一个休眠的标签页不会拨号。
- **长按标签页**编辑或删除这台机器；连接还在时，**断开**也在这个对话框里。标签页上现在
  一个按钮都没有，所以点到标签页只会切换机器，不会误断开连接。断开后标签页仍然保留 ——
  标签页是一台配置好的机器，不是临时视图。
- **长按 → Terminal** 在那台机器上开一个 shell，覆盖在 Harness 页面上。`pi` / `opencode`
  按钮会在**对端**敲这两个命令，对端明确说没有的会被置灰。**Web** 回到 Harness 页面但
  shell 继续跑；**Close** 只结束这个 shell。软键盘上方那条键条里有 `Ctrl`（为下一个键
  锁存一次）、`Esc`、`Tab`、方向键、**Copy**（选区）和 **Paste**（剪贴板），因为软键盘
  没有这些键。

## 文档

本文件其余部分是工程记录：架构为什么是这样、实测了什么、怎么测的，以及塑造了它的那些失败。
它很长是有意的 —— 每一节都是一个花了代价才换来的决定。

| | |
| --- | --- |
| [Why the architecture is what it is](#why-the-architecture-is-what-it-is) | 不内嵌 Node、一条连接而非两条、teardown 契约 |
| [Layout](#layout) | 每个文件及其归属 |
| [Building](#building) | 工具链、wrapper、helper 脚本、预览与模拟器 |
| [Signing](#signing-and-why-a-debug-install-is-not-good-enough) | 为什么 debug 安装是安全漏洞而不是便利 |
| [The app's own SSH key](#the-apps-own-ssh-key) | 密钥存在哪、靠什么保护 |
| [Diagnosing a connection](#diagnosing-a-connection) | 连不上时该看什么 |
| [What was verified, and how](#what-was-verified-and-how) | 验证记录表 |
| [The connect attempt that nobody owned](#the-connect-attempt-that-nobody-owned) | 被取消的连接曾经泄漏的那条会话，以及会话为什么归窗口所有 |
| [Split screen](#split-screen-and-the-session-that-outlived-the-window) | 真正断线的原因，以及现在什么能扛过活动重建 |
| [Known gaps](#known-gaps) | 目前还做不到什么 |

> 技术细节一律以英文原文为准，中文部分不重复翻译，避免两份说明逐渐说不到一起去。

---

# The engineering record

The sections below are in English only. They are the record of what was measured and
why each decision is what it is; translating them would create two descriptions that
drift apart, and the code and the tests only ever reference one.

## Why the architecture is what it is

### No embedded Node

The obvious way to reuse the desktop app's logic would be to run Node on the
phone. It cannot work, and the failure is total rather than partial:

> "The `child_process` and `cluster` modules are not available."
> — nodejs-mobile's own documentation

The desktop connection layer *is* `child_process.spawn` — spawn `ssh`, parse its
stdout, spawn a second `ssh -N -L`. Embedding Node would therefore reuse **none**
of it, while adding a Kotlin↔Node bridge, ~11 MB per ABI of `libnode.so`, and a
runtime that is still on Node 18 (end-of-life April 2025).

The second way — bundle an `ssh` binary and spawn it — is legal but worse: since
Android 10 a writable app directory is not executable at all, so the binary must
ship inside the APK's native library directory *and* force legacy packaging
app-wide, and it would arrive with no `/etc/passwd`, no `~/.ssh`, no
`known_hosts`, and no `ssh_config`.

So the ~400 lines were ported to Kotlin. Everything a JVM SSH library replaces
the `ssh` binary with is one in-process session — which makes the desktop app's
*two* connections per device collapse into one.

### One connection, not two

The desktop app opens two SSH connections per device: one to run the server, one
bare `ssh -N -L` for the forward. Both exist only because `ssh` is a program with
one job per invocation. `RemoteSession` asks a single JSch `Session` for an exec
channel *and* a local forward, so there is one connection and one thing to tear
down.

### The teardown contract is unchanged, and it is the load-bearing part

A remote command started over SSH does **not** reliably die when the connection
goes away. Measured on the desktop project: a plain `exec dsh web`, and even one
under `ssh -tt`, both survived the client being killed outright, leaving an
orphaned server holding the remote port.

The fix is to block the remote program on stdin instead. sshd hands it a pipe
that reaches EOF the moment the connection ends, however it ends, so the
backgrounded server is always reaped:

- POSIX: `dsh web … & child=$!; cat > /dev/null; kill $child; wait $child`
- Windows: `[Console]::In.ReadToEnd()` in a `try/finally` that tree-kills the shim

**This is why `RemoteSession.stop()` closes stdin first** and only then drops the
forward, the channel and the session. Closing the connection first would leave
the far side holding the port with nobody to tell it otherwise.

### Persistent hosts: the one mode that does not reap

Everything above is built around reaping: close the tab, end the far side's
Harness. A machine marked **Persistent host** is the deliberate exception, and
its contract lives in the same place as the desktop client's —
`dsh-tabs/docs/contract.json`, block `persistent`.

**The unit is the host, not a Session.** Everything in one DSH home lives in one
`dsh web` process, so one switch makes every Session in that home persistent;
there is no per-Session granularity that could mean anything, and two Harnesses
over one home cannot share a Session's write lease.

**Adoption, not takeover.** `Remote.persistentEnsureProgram` either prints the
URL of a host already recorded in `~/.dsh/dsh-tabs/host.json` (adopted) or starts
one detached and records it. Adoption is checked against facts a recycled pid
cannot fake: the pid is alive, the image is a node process still running
`dsh … web` **when the platform exposes the command line**, and the port accepts
a connection. **An unreadable command line is unknown, not a denial**: a host
started by an ssh session on Windows runs in session 0 under an elevated token,
and a non-elevated reader gets no `CommandLine` for it. The desktop client learned
that on 2026-12-03 by deleting the record of a live host; this port carries the
same rule because the programs are byte-identical. The rest of the same repair is
here too: a missing record is rebuilt from the log's last readiness line, the
listening socket and a token exchange; a failed start kills its own process tree;
and `stop` keeps the record when the kill is refused. The Session lease itself is
never stolen: DSH gives it no expiry on purpose.

**The channel is not the host's lifetime, and that is a measured rule here too.**
The ensure program is a one-shot command: the client reads the readiness line and
then closes the channel itself. On a real Linux host whose login profile leaves a
background process holding the session's stdout, the channel *never* closes —
`ssh host 'echo hi'` does not return either — so waiting for it would hang every
connect. That is the same reason the desktop client kills its ssh client once the
URL is in hand.

**Closing means letting go.** `RemoteSession.stop()` still closes stdin for an
ordinary session; for a persistent one it drops only the forward and the session,
and the Harness keeps running. `RemoteSession.terminate()` runs
`Remote.persistentStopProgram` — kill the recorded pid, remove the record — and
only the **Stop host** button calls it.

**The programs are byte-identical to the desktop's**, and `RemoteParityTest`
compares all five against the contract. A hand-escaped 6 KB PowerShell string is
where transcription errors hide, so `Remote.kt` keeps them as raw strings with
the dollar sign written as a section sign and two markers (`@@HOME@@`,
`@@ENTER@@`) substituted at use time; the lines are flush-left because their
leading spaces and tabs are part of what runs.

### The forward is the library's, not ours

`Session.setPortForwardingL(0, "127.0.0.1", remotePort)` is the same thing
`ssh -L` does, and port `0` asks the OS for a free port and returns it — the
desktop app has to allocate its own port and hope nothing takes it in the gap.

It would be a mistake to hand-roll this. A listener that accepts the WebView's
connection has to implement HTTP/1.1 correctly: persistent connections by
default, chunked framing, `Upgrade` for the WebSocket the Harness UI uses,
half-close, no double-chunking. JSch already bridges a loopback connection to a
`direct-tcpip` channel, which is the identical job with a well-tested
implementation.

### Host keys: trust on first use, then pin

**JSch's `StrictHostKeyChecking=no` is weaker than OpenSSH's `accept-new`, and
that is a security bug waiting to happen.** In `Session.doCheckHostKey` the
changed-key branch is only reached when the setting is `ask` or `yes` — so with
`no`, a *changed* host key is accepted silently. A rebuilt machine, or something
in the middle, would be trusted without a word.

`TrustOnFirstUse` implements the real thing: accept a key never seen before and
report it so it can be pinned, and refuse a key that differs from the pinned one
with an explanation. The pin lives in the device record.

### Why `minSdk 34`

Modern OpenSSH offers `ssh-ed25519` host keys and `curve25519-sha256` key exchange
first. Android's platform only gained Ed25519 signatures and XDH at API 33. The
target device runs API 36, so the floor is set where the platform already does part
of the work.

### BouncyCastle is not optional, and this was measured

JSch ships its Ed25519 implementation under `META-INF/versions/15/` in a
**multi-release JAR**, and Android's runtime does not implement those: it links the
base class, whose constructor is

```java
throw new UnsupportedOperationException("SignatureEd25519 requires Java15+");
```

Measured on the device, against a real OpenSSH 9.5 server offering only
`ssh-ed25519`, that produces:

```
Algorithm negotiation fail: algorithmName="server_host_key"
  jschProposal="ecdsa-sha2-…,rsa-sha2-…"   serverProposal="ssh-ed25519"
```

The awkward part is that the platform **does** have Ed25519 — the probe reports
`ED25519_SIGNATURE=true` on this device — but JSch cannot reach it, because the
class that would call it is the one Android refuses to load. So `bcprov-jdk18on` is
not a duplicate of platform crypto here; it is the only route JSch has. It must
also be **registered** as a provider at start-up, or the same handshake fails with
the library sitting unused on the classpath — a worse bug, because it looks like
the fix did nothing.

### Cleartext to loopback, and only to loopback

From API 28 the platform refuses cleartext by default, and WebView enforces it
per host, so a blocked navigation fails with no useful explanation. Two separate
mechanisms are in play and are easy to conflate:

- **Android's cleartext policy** — `res/xml/network_security_config.xml` keeps
  `cleartextTrafficPermitted="false"` as the base and re-opens exactly
  `127.0.0.1`, `localhost` and `::1`. Nothing else in the app may speak cleartext.
- **The web platform's "potentially trustworthy origin"** — `http://127.0.0.1` is
  a secure context by definition, so `ws://` from the page is not mixed content.
  This does **not** substitute for the policy above: a loopback page can be a
  secure context and still be refused.

### A terminal is its own ssh session, with xterm.js in a WebView

**Why a second connection.** The Harness tab's session has an owner with opinions: its
exec-channel watchdog turns a tab into something the operator can act on when the far
side's server ends, and a reconnect replaces the server. A shell attached to that
lifetime would die whenever the Harness restarted — and the Harness restarting is
exactly when an operator is most likely to be in a shell, looking at what broke. So a
terminal opens its **own** SSH session, the way the desktop client opens one `ssh -tt`
per terminal, and the two are independent: `×` on the tab does not close the shell, and
`Close` on the shell does not touch the Harness.

**One way to build a session.** The transport was extracted into `Ssh.kt` and both
`RemoteSession` and `TerminalSession` call it. That is not tidiness: the three things
that must not differ between two connections to the same machine are *which host key is
accepted* (`TrustOnFirstUse`, changed keys refused), *which credential methods are
offered* (`password,keyboard-interactive,publickey` for a password; `publickey` for a
key), and *what keeps the socket alive* (JSch's keepalive is in **milliseconds**, and a
literal 20 is fifty pings a second, not one every twenty seconds). A second, hand-rolled
session setup would have been a second security model reachable from the same device
record.

**The pty is the point.** `ChannelShell` with `setPtyType("xterm-256color")` and
`setPtySize(cols, rows, 0, 0)`, set **before** `connect()`, and the streams asked for
before it too — JSch's ordering rule, the same one the Harness connect documents. A pipe
would give a shell that wraps at 80 columns for ever and refuse full-screen programs; the
pty is what makes `vim`, a progress bar and `Ctrl-C` behave.

**Rendering is xterm.js, not a native emulator.** The desktop client already renders its
terminals with xterm.js, and reimplementing the VT parser for Android is the part of a
terminal an operator notices least when it is right and most when it is wrong. The page
is a local asset; the bridge gives JavaScript three functions — output in, input out,
the size the fit addon computed out — plus copy/paste. Output is **coalesced** at one
frame (16 ms) and the undrawn queue keeps its *tail* at 256 KB, because a build log is
thousands of reads and tab nobody is looking at must not grow without bound.

**UTF-8 is decoded across chunk boundaries.** A pty splits a multi-byte character
whenever it likes, and decoding each read on its own puts `�` in the middle of a Chinese
character in a build log. `Utf8Chunker` holds the incomplete tail until the next read,
decodes invalid bytes with the platform's replacement so a broken stream cannot stall,
and is covered by JVM tests for the two-, three- and four-byte cases.

**The soft keyboard has no `Ctrl`, no `Esc` and no arrows.** The key bar writes exactly
the bytes xterm would for those keys, and `Ctrl` latches for the next key — the way the
key on a real keyboard behaves. **Copy** asks the page for the selection and puts it in
the phone's clipboard; **Paste** sends the clipboard into the shell as input.

**The presets are command names, run on the far side.** `pi` and `opencode` are installed
where the work is — the phone cannot run them — so the buttons type their names into the
shell. Each is probed with `command -v` (POSIX) or `where` (Windows) on the same session,
and only an explicit "not found" greys a button out: an unanswered probe leaves it
enabled, because hiding a feature on a failed probe is how an operator concludes it does
not exist.

**What a window recreate can and cannot keep.** A WebView cannot outlive its activity, so
the renderer goes with it; the shell does not. `Terminals` is the same registry the
Harness sessions use, the next window adopts the shell and rebinds its output, and the
scrollback is the one thing that is lost — the process, the pty and everything running
in it are untouched. The foreground service stays up while `Sessions` **or** `Terminals`
holds anything.

**What a terminal is not.** It is the account's own login shell: exactly the access the
SSH account already has, no more and no less. Host keys are pinned by the same store,
and a password is held for the run only. A terminal is not a way around the rest of the
app's rules; it is a way to use the same rules interactively.

## Layout

```
app/src/main/java/dev/dshtabs/
  Remote.kt          what to run on the far side — a port of the desktop app's remote.js
  RemoteSession.kt   one SSH session: run the server, forward a port, tear down
  Ssh.kt             one authenticated session, built the one way both kinds use
  Terminal.kt        a shell channel on a pty, its agents and its key encodings
  TerminalView.kt    xterm.js in a WebView: output batching, resize, the JS bridge
  HostKeys.kt        trust on first use, then pinning
  Device.kt          the machine record and its book
  MainActivity.kt    the tab bar, the Harness pages and the terminal
  SessionService.kt  keeps a session alive with the screen off
  Notifications.kt   the one notification this app posts
  App.kt             start-up: where the book lives, and the notification channel
```

`app/src/main/assets/terminal/` carries **xterm.js 6.0.0** and its fit addon, both
MIT and both vendored: the terminal page is a local asset and the app has no network
dependency to fetch a renderer from. The Kotlin side never parses an escape sequence;
it moves bytes and tells the pty how wide the window is.

`Remote.kt` is a **port**, and its comments were ported with it, because each one
records a failure that was paid for once already.

### The launcher icon

```
design/ic_launcher.svg                                 the icon as one picture, under three launcher masks
app/src/main/res/drawable/ic_launcher_background.xml   the window's surface — a flat tile, and nothing else
app/src/main/res/drawable/ic_launcher_foreground.xml   the window, its tab bar, and two machines on a dashed link
```

The two layers are **one drawing split in half**. The background is a flat colour on
purpose: a launcher masks each layer with a shape the application never sees — circle,
squircle, rounded square — and a gradient or an edge would be cropped somewhere
unpredictable, while a flat tile looks the same under all of them.

**The layout is the desktop icon's drawing, re-laid-out — not scaled.** A launcher is
only obliged to keep the central 66dp circle of the 108dp canvas, so the mark has to
fit inside it, and the desktop drawing runs corner to corner. Transposed straight down
it would lose the outer corners of both machines; the version here moves them closer
in and further apart, which turns a 56x34dp footprint into 50x48dp. A wide, short mark
inside a circle wastes the top and bottom of every mask it is drawn under, and the
measured cost of that is visible: the first attempt at this looked empty in all three
previews. The furthest corner now sits 32.6dp from the centre against the 33dp the
safe circle allows.

Two consequences of the format are worth knowing before editing either file:

- **A `VectorDrawable` path has no dash attribute.** There is no `strokeDashArray` in
  the format, so each dash on the links is a separate `<path>` and each gap is a real
  gap between two of them. The round caps are what make a short segment read as a dash.
- **The tab bar is a filled shape, not a stroke**, for the same class of reason: a
  2dp stroke is a hairline that a launcher's own scaling can drop.

The desktop client's `assets/icon.svg` is the same drawing for a square canvas, where
it can use the corners and where the small rungs come from a second file. The two are
kept in step by hand.

### The parity test, which did not exist until it found two differences

This README used to say that `../dsh-tabs/tools/parity.mjs` ran both clients over
the same inputs and failed on any difference. **That file was never written.** Two
implementations of one protocol were kept in step by nothing at all, so
`app/src/test/java/dev/dshtabs/RemoteParityTest.kt` was written to be the check
that was promised — and it immediately found two differences:

1. **The readiness pattern is equivalent but not byte-identical.** JavaScript's
   `RegExp.source` keeps an escape it does not need, so the desktop writes
   `http:\/\/` where Kotlin writes `http:[/]/`. Same pattern, same matches. The
   test compares them with redundant escapes stripped, which is what the claim
   should have been.
2. **The Windows program had genuinely diverged, and this client was ahead of it.**
   It resolved `node` rather than trusting the `.cmd` shim, reported what it
   resolved, and watched the child for 60 seconds, because the desktop's version
   hung forever when `dsh` exited without announcing a URL.

**The second difference is closed, and this paragraph is the correction of a claim
that stood here until the desktop caught up.** The desktop adopted all of it — node
resolution, the report of what it resolved, and the 60-second watchdog — so the two
programs are now **byte-identical**, which is what the parity test asserts today:

```
ok  the Windows program is byte-identical to the desktop client's
```

That makes this client *behind* nothing and *ahead* of nothing; it is the same
program written twice. Reading "this client is ahead" here would tell you the
desktop's Windows branch lacks a watchdog it has had since the commit that adopted
it, and the honest way to check is the test rather than this prose. The history is
kept because it is why the watchdog exists at all: the failure was found here
first.

Its baseline is the desktop's **published contract**, `../dsh-tabs/docs/contract.json`
— generated there and pinned by that repository's own suite — not a copy of whatever
the desktop code last printed. The test **reads that file out of the sibling
repository**, so nothing has to be copied and nothing can go stale; the two
repositories are kept under one parent (`dsh-workspace/`) partly so that is possible.
Changing the desktop contract fails these tests on the next run, which is the signal
to decide whether this client needs the same change.

A checkout of this repository on its own still works: the test falls back to a
`contract.json` in its own test resources, and when neither file exists it fails and
says which path it looked in rather than passing with nothing to compare.

```
gradle testDebugUnitTest      # 85 checks, on the build machine, no device needed
```

POSIX and Windows are both held to exact bytes. Windows used to be held to something
weaker — the fragments both clients shared had to be present in both, and each
addition this client had made had to still be there — because the two programs really
were different. They are not any more, and an equality check is strictly stronger
than a fragment list: a list can only prove that the pieces somebody thought to name
are still present, and both clients could hold the same broken program.

### The dot that stayed grey, and the class of bug behind it

A connected machine kept a **grey dot**. Nothing was wrong with the connection and
nothing was wrong with the state machine: `renderTabs` set `isSelected`, `isEnabled`
and `isActivated` on the dot from the tab's state, and `dot.xml` was a selector over
exactly those three states. **`tab.xml` named `@drawable/dot_idle` directly instead
of `@drawable/dot`**, so the background was a plain grey oval that read none of them.
`dot_running`, `dot_starting` and `dot_failed` existed as files, were referenced by
the selector, and could not be reached.

The reason it survived every check this project had is worth stating, because it
generalises: **a state list has no failure mode.** It compiles, it packages, it
renders, and it throws nothing. A selector whose view never receives the state it
selects on just shows its default colour for ever — and unlike the rest of this app's
bugs, no test on the build machine could see it, because nothing in the JVM test
source set can inflate a layout.

`TabDotResourcesTest` closes that hole, and it deliberately checks the **class**
rather than the instance. It reads the layout, the selector and `MainActivity` as
text and asserts that **the set of states the code sets is the set of states the
selector reads**. A test that only looked for the one wrong string would have caught
this bug and not the next one; comparing the two sets catches a state added on either
side alone, which is the shape of the mistake. Two guards keep the comparison honest:
a selector with no unconditional default item would draw nothing at all when no state
matches, and two empty sets are equal, so neither side may be empty.

### The `×` that disconnected the tab you meant to select

Reported from use on the pad: **switching tabs disconnected one instead.** The bar put
a 22dp `×` on every tab, 4dp from the label, inside a row only 36dp tall — under the
platform's 44dp touch guidance. The target for "select this tab" was smaller than the
destructive one beside it, so a tap aimed at a tab's right edge stopped that machine,
and the way back was a CONNECT. That is what made it read as "close and reconnect".

The close control is now shown **only on the selected tab**, and the row is 44dp with
10dp between the label and the `×`. It is `INVISIBLE` rather than `GONE` on the other
tabs: the tab keeps its width, so selecting one cannot shift its neighbours under the
next tap, and the empty area still belongs to the row — a tap there selects, which is
the point. Stopping a session is now something done to the tab already on screen;
switching is just switching.

`TabBarTest` reads `MainActivity.kt` and `res/layout/tab.xml` as text, for the same
reason the dot test does — nothing in the JVM source set can inflate a layout — and
pins the three properties: the close control is tied to `index == activeIndex`, the
row is at least 44dp, and the control is at least 8dp from the label and 24dp square.

That was an improvement, not the end of it. A button on the row was still a smaller
target beside the one the finger meant, and two more reports came in with it: setting
several addresses made the device form overlap, and a tab still had a control on it.
The `×` is now gone entirely. The 48dp row holds only the state dot and the label;
**Disconnect** is a full-width 48dp control in the device dialog that long-press opens,
shown only for a machine with a session actually up, and the panel spells the gesture
out once there is more than one machine. The address field holds three lines and
scrolls at six, with more room between fields, and both palettes were refreshed
together against the same measured contrast floors. `TabBarTest` now pins the new
contract instead of the old one: no control on a tab, no action wired into its click
handler, and a wired, full-size Disconnect in the dialog.

## Building

**What you need:** JDK 17, the Android SDK with platform 36 and build-tools 36.0.0,
and `adb` on the `PATH`. Gradle itself is not required — `gradlew` brings its own.

The three variables the build reads are `ANDROID_HOME` (or `ANDROID_SDK_ROOT`) and
`JAVA_HOME`. An Android Studio install sets the first two for you. A shell that has
them can call `adb`, `sdkmanager` and `java` directly.

`tools\android-env.ps1` is a dot-sourceable form of the same thing, plus
`Test-AndroidEnv` to report what each tool reports, and `Get-AndroidDevice` to hand
back the attached device's serial. It reads defaults from the environment, so on a
normal install there is nothing to configure:

```powershell
. .\tools\android-env.ps1
Test-AndroidEnv
```

**One machine's layout, as an example rather than a requirement.** The machine this
was developed on keeps its toolchain unpacked in a directory of its own and names the
paths in `tools\android-env.local.ps1`, which git ignores:

```
<toolchain>\jdk17            Temurin JDK 17
<toolchain>\gradle-8.9       Gradle 8.9 (AGP 8.7.3 requires 8.9+)
<toolchain>\android-studio   Android Studio 2026.2.1 (Rabbit 1)
<toolchain>\scrcpy           scrcpy 4.1, live device mirroring
<android-sdk>                command-line tools, platform 36, build-tools 36.0.0
```

`<toolchain>` and `<android-sdk>` stand in for whatever directories that file names
on your machine. The real names are deliberately left out here, for the same reason
the file itself is ignored.

Those paths are on that machine's user `PATH` as well. Nothing in the build depends
on them: the local file exists so that no *tracked* file has to carry one machine's
directories.

### The wrapper and the distribution

`gradlew`, `gradlew.bat` and `gradle-wrapper.jar` are all committed, and
`gradle-wrapper.properties` names the official distribution. That is what a clone
needs, and `.\gradlew.bat assembleDebug` is the entry point — prefer it to a
globally installed `gradle.bat`, because the wrapper pins the version to the
project. The distribution is extracted into `~\.gradle\wrapper\dists` on first use,
so the first build needs a network and later ones do not.

**The official URL is committed; a machine that cannot reach it overrides locally.**
TLS to `services.gradle.org` failed through this project's development proxy at the
time, while `dl.google.com`, `repo1.maven.org` and `github.com` all succeeded through
that same proxy, and `gradle wrapper` refused to write the URL at all: `Test of
distribution url … failed`. That is a property of one machine, not of the project, so
it does not belong in a tracked file — a pin to a path that exists on one machine is
not a default, it is a break waiting for the first person who clones this.

Gradle's wrapper reads `distributionUrl` from `gradle-wrapper.properties` and honours
**no environment variable** for it, so there is no override to set — an earlier version
of this section claimed `GRADLE_DISTRIBUTION_URL` did that, and it does not; the
wrapper jar contains no such name. The workarounds are therefore local by nature:

- **Leave the edit uncommitted.** Point `distributionUrl` at a zip you unpacked
  yourself, build, and never commit that line. `git update-index --skip-worktree
  gradle\wrapper\gradle-wrapper.properties` keeps it out of your diffs while the file
  keeps the portable value in the repository.
- **Pre-seed the cache instead of downloading.** The wrapper extracts into
  `~\.gradle\wrapper\dists\gradle-8.9-bin\<hash>\`, where `<hash>` is the MD5 of the
  `distributionUrl` string rendered in base 36, and it downloads nothing when the
  distribution is already there. The official URL hashes to
  `90cnw93cvbtalezasaz0blq0a`, so a local `gradle-8.9-bin.zip` copied to

  ```powershell
  $d = "$env:USERPROFILE\.gradle\wrapper\dists\gradle-8.9-bin\90cnw93cvbtalezasaz0blq0a"
  New-Item -ItemType Directory -Path $d -Force | Out-Null
  Copy-Item <your>\gradle-8.9-bin.zip $d
  ```

  is unpacked on the next `.\gradlew.bat` with no network at all. This is the route to
  prefer, because it leaves every tracked file portable and touches nothing in the
  repository.

One packing detail bites either way: build the zip with `bsdtar`, **not**
`Compress-Archive`. The latter omits directory entries, and the wrapper's unzip then
fails with `Could not unzip … (The system cannot find the path specified)` on the
first file — `tar -a -c -f gradle-8.9-bin.zip gradle-8.9` from the parent directory
produces an archive Java can read. A correctly built `gradle-8.9-bin.zip` is
136,135,026 bytes over 305 entries and starts with a `gradle-8.9/` directory entry;
its SHA-256 is `A4004742E8DE74A6CB564CA792E0A228A2686AFF7EE628DC733799D0933F99A5`.
The official archive is 136,114,148 bytes — a few kilobytes smaller, because the two
were not produced by the same packer, so compare entry structure rather than size.

The wrapper jar is the one Gradle itself embeds, as entry `gradle-wrapper.jar`
inside `gradle-<ver>\lib\plugins\gradle-wrapper-main-<ver>.jar`. Merging
`gradle-wrapper-main` with `gradle-wrapper-shared` by hand does **not** work: the
result compiles nothing and dies on `NoClassDefFoundError:
org/gradle/cli/CommandLineParser`.

```
.\gradlew.bat assembleDebug
.\gradlew.bat assembleDebug --offline
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

`local.properties` points at the SDK and is machine-specific, like
`tools\android-env.local.ps1`.

### The helper scripts

`tools\` wraps the loop so a change can be compiled, installed and *looked at*
in one command:

```
.\tools\build.ps1                          # compile only
.\tools\build.ps1 -Offline                 # from the Gradle cache, no network
.\tools\build.ps1 -Install                 # compile and push to the device
.\tools\build.ps1 -Install -Shot -Label 04-tabs   # …and capture a screenshot
.\tools\shot.ps1 -Label 05-empty            # capture the current screen
.\tools\shot.ps1 -NoLaunch                  # capture without launching the app
```

With more than one device attached the target is a choice rather than a fact:
"the first one `adb` lists" changes with the order the transports come up, and
the wrong pick installs onto the wrong device or photographs it without saying
so. Both scripts prefer an **emulator** when there is one — it is the device
that cannot be locked, which is what makes it usable for a capture run — print
which one they chose and what else was attached, and take `-Serial` to override
that. `shot.ps1` refuses a serial that is not attached instead of falling back
to whichever device it finds:

```
.\tools\build.ps1 -Install -Shot -Label 06-tabs -Serial emulator-5554
```

`shot.ps1` writes to `.shots\`, alongside a `<label>.small.png` scaled down for
sharing. It wakes the screen first, and **reports mean brightness** so a black
frame cannot pass silently — `screencap` succeeds on a sleeping or locked device
and returns a perfectly valid all-black PNG, which is exactly the failure that
wastes an afternoon.

One limit is worth knowing before it does: **a locked device cannot be
photographed.** Android will not composite app windows while the keyguard is up,
so the framebuffer is black however awake the panel is. `wm dismiss-keyguard`
only works when there is no secure lock. Unlock the device first, and keep it
unlocked for the duration of a capture run.

### Previews without a device

Android Studio carries `layoutlib.jar` (61 MB, in `plugins\design-tools\lib\`)
which renders layouts and Composables **on the host**, so the preview does not
need the device, an emulator, or an unlock. Launch the IDE with:

```
<toolchain>\android-studio\bin\studio64.exe
```

### The emulator

An AVD exists and is called `dsh_tablet` — Pixel Tablet, Android 15 (API 35),
`google_apis`, `x86_64`. It is registered in `~\.android\avd\` and Android Studio
picks it up as a run target without further setup.

```
emulator -avd dsh_tablet
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

The image is `x86_64`, not `arm64-v8a`: the host is Intel, and an arm64 image
would need full instruction emulation, which is slow enough to be useless for
watching a WebView paint.

Four settings in `config.ini` were changed from the profile defaults, because the
defaults are wrong for this machine and for this app:

| key | default | set to | why |
| --- | --- | --- | --- |
| `hw.gpu.enabled` | `no` | `yes` | `no` forces software rendering; a WebView is then unwatchable |
| `hw.ramSize` | `2G` | `4G` | the host has 31.8 GB; 2G makes Android kill the session |
| `vm.heapSize` | `192M` | `512M` | the app's own heap, separate from `hw.ramSize` |
| `hw.keyboard` | `no` | `yes` | type on the PC instead of a soft keyboard |

**Running it needs WHPX, and WHPX is now active.** `HypervisorPlatform` and
`VirtualMachinePlatform` were enabled with `dism` and committed by a reboot.
Before it, `emulator -accel-check` exited 6; after it:

```
accel:
0
WHPX(10.0.26300) is installed and usable.
accel
```

Verified end to end: the AVD booted Android 15, `adb install` succeeded, the app
launched, and a screenshot came back at 2560x1600 with the UI drawn. Graphics run
on the host GPU — `GLES: Google (Intel), Android Emulator OpenGL ES Translator
(Intel(R) Arc(TM) B580 Graphics)`.

Two things about this produce misleading messages, and both cost time if
believed:

- `emulator -accel-check` reporting *"Android Emulator hypervisor driver is not
  installed"* names the **legacy AEHD driver**, which this setup does not use and
  does not need — with `HypervisorPlatform` enabled the emulator uses WHPX. That
  message appeared *after* the features were installed but *before* the reboot,
  when it was true for the wrong reason.
- **Feature package state does not prove the hypervisor is up.** Installing the
  features reports success immediately, but the packages sit at `Install Pending`
  (CBS `0x60`), not `Installed` (`0x70`), until the reboot commits them. The only
  reliable check is
  `(Get-CimInstance Win32_ComputerSystem).HypervisorPresent`, which must read
  `True`.

The `dism` and `bcdedit` commands need an elevated shell. Approval prompts are
disabled in the assistant's session, so elevation is done by hand:
`<toolchain>\enable-hyperv.cmd` and
`<toolchain>\set-hypervisor-launch.cmd` each re-launch themselves via
`Start-Process -Verb RunAs` and need one UAC click. The scheduled-task route
(`schtasks /create /rl HIGHEST`, or `Register-ScheduledTask` with
`RunLevel Highest`) does **not** work here — both fail with "Access is denied",
because creating a highest-run-level task is itself an administrator operation.
`bcdedit` also rejects the `{current}` alias on this machine's localised
Windows; enumerate with a bare `bcdedit /enum` instead. In the end
`hypervisorlaunchtype` needed no change — enabling the features set it.

## Signing, and why a debug install is not good enough

`assembleDebug` produces an APK with `android:debuggable` set, and that is not
cosmetic: it is what makes `CryptoProbe` reachable. The launcher activity is
exported, so any app on the device can start it with extras of its own choosing,
and on a debug build the probe answers. See "The probe is debug-only" for what those
extras can reach — this app's real private key is one of them.

```
.\gradlew.bat assembleRelease
adb install -r app\build\outputs\apk\release\app-release.apk
```

The release signing key lives **outside** this repository, under a directory of its
own, pointed at by `%USERPROFILE%\.android-keys\<name>.jks` in `keystore.properties`.
That file — path, alias and passwords — is ignored by git. Both decisions are the same
one: a signing key that reaches a repository has to be treated as compromised, and the password beside
it makes that worse rather than better. The build works without the file; a missing
`keystore.properties` produces an unsigned release APK, exactly as before, instead
of failing.

Two details about `keystore.properties` that cost a build each:

- **`storeFile` is absolute.** AGP resolves a relative value against the Gradle
  *daemon's* working directory rather than the project root, so `../<keys-dir>/…`
  resolves to `~/.gradle/daemon/8.9/<keys-dir>/…` and the build fails with
  "keystore file not found" naming a path nobody wrote.
- **A different key is a different app.** Android identifies an app by its signing
  key, so a release build cannot update a debug install, or another machine's release
  install. It has to be uninstalled first — which takes the device book and the app's
  own SSH key with it. Back the book up first if the machines in it are more than a
  few taps to retype:

  ```
  adb shell run-as dev.dshtabs cat files/dsh-tabs.json > dsh-tabs.json
  ```

  That only works while a debuggable build is installed, which is the one moment the
  book is easy to read — worth doing *before* the switch, not after.

## The app's own SSH key

One key, generated on the phone, pasted into as many `authorized_keys` files as the
operator likes. Ed25519, because that is what modern OpenSSH offers first and
because it is short enough to read off a screen.

**It is generated by JSch, which works only because BouncyCastle is a dependency** —
the same finding that made the handshake work at all. `KeyPair.genKeyPair(jsch,
ED25519)` goes through exactly the class Android's runtime cannot load by itself, so
this feature and that dependency are one decision rather than two.

The private half is written with a passphrase, and the passphrase is a random value
kept in `EncryptedSharedPreferences`, whose master key lives in the Android
Keystore. So the key on disk is ciphertext and the thing that decrypts it is
hardware-backed where the device supports it. That is not a defence against someone
holding an unlocked, rooted phone — it is a defence against a key that outlives the
app, through a backup, a file manager, or a copy made while debugging.

Two overload bugs were paid for here, and they are worth naming because both produce
a failure that points at the wrong thing:

- `KeyPair.load(jsch, prvfile, pubfile)` — the second string is a **`.pub` file
  path**, not a passphrase. Passing a passphrase there makes JSch try to open a file
  *named after the passphrase* and fail with `FileNotFoundException` naming it. The
  fix is to read the bytes and use `load(jsch, prvkey, pubkey)`, then `decrypt()`.
- `JSch.addIdentity(name, prvfile, passphrase)` **does not exist**. The three-argument
  form is `(name, prvkey, pubkey)`, so a passphrase lands in the `pubkey` slot. The
  fix is the four-argument `(name, prvkey, pubkey, passphrase)`.

Both are the same mistake in different clothes: JSch overloads its arguments by
position with no type distinction, so a wrong call compiles and fails later in a way
that describes the wrong file.

**Replacing the key is deliberate.** The button says what it will cost — every
machine that already has the current public key will refuse this app until the new
one is pasted there — because an app cannot reach into those files to clean up after
itself, and pretending otherwise would be worse than saying so.

## Threading: the bug that killed every first connect

`RemoteSession.open` runs on `Dispatchers.IO`, and it reports progress through
callbacks. A callback that touches a view therefore runs on a worker thread, and
the process dies:

```
CalledFromWrongThreadException: Only the original thread that created a view
hierarchy can touch its views. Expected: main  Calling: DefaultDispatcher-worker-2
  at MainActivity.showTranscript(MainActivity.kt:431)
  at MainActivity$startSession$1… (MainActivity.kt:467)
  at RemoteSession$Companion$open$3… (RemoteSession.kt:123)
```

**Kotlin's dispatchers do not save you here**, and that is the part worth
remembering. They only switch threads when the *dispatcher* changes, so a plain
lambda invoked from inside `withContext(Dispatchers.IO)` stays on the worker no
matter what dispatcher the enclosing coroutine declared. Declaring a coroutine
scope is not a thread guarantee for the callbacks you hand to a library.

The rule that fixes it is in the code: every callback that reaches a view goes
through `onMain`, and `render`/`renderTabs` are annotated `@MainThread` so the
constraint is visible rather than inferred.

An uncaught exception is now written to `files/last-crash.txt` as well as logcat,
because a crash during a connection is the worst place to lose information — the
transcript panel that would have explained it never rendered, and logcat rotates.

## A remote that cannot start must not hang

The Windows branch launches the far side with `Start-Process`. When that produced
no process at all — measured against this project's own machine, where `dsh` exits
on a profile it cannot resolve — the program reached `[Console]::In.ReadToEnd()`
and waited, and the client waited for a readiness line that would never come. The
operator saw a connection that neither finished nor failed.

The program now watches the child for 60 seconds and writes to stderr if it dies
first, so the failure arrives as a transcript line:

```
! dsh exited with code  before announcing a URL
```

**The gap after `code` is not a typo in this document.** It is what the program
prints, and it is a PowerShell limitation rather than a decision: `Start-Process
-PassThru` leaves `$proc.ExitCode` unset unless it is also given `-Wait`, and `-Wait`
would block and defeat the very loop that is watching. `WaitForExit()` and `Refresh()`
do not fill it in either (verified on PowerShell 5.1). The blank is kept rather than
papered over, because a made-up code would be worse than none.

combined with the child's own stderr, which for the case above is the full Node
stack trace naming the path it could not resolve.

## `Auth fail for methods 'publickey,password'` is almost never about the key

This cost an hour on a working setup, and the mistake was reading the message as
being about the key. It is not a statement about the key at all — JSch produces it
whenever authentication ends without success, and it names the methods the *server*
offered, not the ones the client tried.

**The decisive evidence is on the far side, and it is an absence.** sshd logs
`Failed publickey for <user> … SHA256:<fp>` whenever a client offers a key that is
refused. So:

| The server's log shows | What it means |
| --- | --- |
| `Failed publickey … SHA256:<fp>` | The client offered that key and it was refused — now the key, the file or its permissions are worth looking at |
| **No `publickey` line at all**, only the disconnect | The client never offered a key. If the record's user does not exist on that machine, sshd will not read any `authorized_keys`, so no key can ever appear |
| `Disconnected from invalid user <name>` | That is the answer: the username in the device record is wrong for that machine |

Measured, on a machine where the key was in `authorized_keys` byte for byte, the
file was `600` in a `700` directory owned by the account, and the same key connected
from another host:

```
Received disconnect from <phone> … Auth fail for methods 'publickey,password' [preauth]
Disconnected from invalid user deploy <phone> [preauth]      ← the whole problem
```

The far side named a user that does not exist there at all; the account was a
different one entirely. Nothing about the key was wrong,
and no amount of checking the key would have found it. **Look for the `invalid user`
line before touching the key**, and remember that the failure message cannot tell
the two cases apart:

```
com.jcraft.jsch.JSchException: Auth fail for methods 'publickey,password'   ← refused, or never offered
com.jcraft.jsch.JSchException: USERAUTH fail                                ← a key was offered and refused
```

`USERAUTH fail` with no `for methods` suffix is the narrower message: it means a key
was actually presented. The longer one is the ambiguous case, and the server log is
the only thing that separates them.

## A refused key asks for a password, and keyboard-interactive is not `setPassword`

Two gaps in "use a password when there is no key" were real enough to fix together.

**The first is that one key is every machine's key.** The app generates *one* key and
expects it in as many `authorized_keys` files as the operator likes, so once it exists
every device tries it first. A host where it was never pasted therefore failed on the
key for ever, and the only way out was replacing the key — which breaks every machine
that did have it. The app now treats a **refused** key as a reason to offer the other
method: `isAuthFailure` matches `Auth fail` and `Permission denied` and nothing else,
and only when the credential that failed was a `PrivateKey`. The operator gets one
password dialog, the password is held for the run, and the key is left untouched.

The narrow match matters. A timeout, a closed connection or a host-key mismatch does
not mean the credential was wrong, so none of them may throw away a password or ask
for one — the operator would be retyping a secret the far side never received. The
same rule clears a password only when the attempt that failed was actually a
`Credential.Password`, which is why `startSession` keeps `credentialUsed` rather than
guessing from the error text after the fact.

**The second is that JSch's `setPassword` does not answer every password prompt.**
It feeds the `password` method. The `keyboard-interactive` method is a different
authentication, and `UserAuthKeyboardInteractive` reads its answers from
`session.getUserInfo()`; with no `UserInfo` it fails `USERAUTH fail` even when the
password is correct. That arrangement is not exotic: a Debian or Ubuntu host with
`KbdInteractiveAuthentication yes` and `PasswordAuthentication no` — the usual PAM
setup — offers *only* keyboard-interactive. The app already listed the method in
`PreferredAuthentications`, so it was advertising a method it could not complete.

`PasswordUserInfo` is the fix: it answers `promptKeyboardInteractive` with the one
secret, once per question, and `promptPassword` the same way. It deliberately answers
`promptYesNo` with **false** — that prompt is a host-key question, and accepting one
would undo `TrustOnFirstUse` — and it keeps `getPassphrase` null, because a password
credential has no passphrase. `AuthTest` pins both the answers and the narrow
definition of an authentication failure.

## Diagnosing a connection

`CryptoProbe` drives the real `RemoteSession` from an adb shell and reports to
logcat. It is inert without its extras, and it is not a separate component — it
hangs off the launcher activity, because that is the only thing a shell may start
without the app exporting a way in:

```
adb shell am start -n dev.dshtabs/.MainActivity \
  --es probeHost 192.168.1.10 --es probeUser me --es probeKeyFile /data/local/tmp/id_key
adb logcat -s DshCryptoProbe:I
```

Add `--ez probeWeb true` to also load the result into a real `WebView` and report
the title, the URL after the token redirect, and the page text. That is how a blank
screen becomes a sentence, and it is what proved the last link in the chain.

### The connection log, for what the probe cannot see

A probe is something you run *instead of* using the app. The failures that matter on a
pad are the ones you notice **afterwards** — the page reloaded under you, the tab went
back to CONNECT, the agent on the far side stopped mid-turn — and by then the process
that knew why may be gone, logcat has rotated, and a release build cannot be read with
`run-as`. Measured, 2026-11-25: a session up since 21:04 ended some time before a new
one at 21:54, the app reconnected by itself, and the only honest answer anyone could
give was "it reconnected". sshd on the far side logs the accepted connection and not
its end, so there was nothing to line it up against either.

So the app keeps its own record at `files/diag/connection.log`, one timestamped line per
decision point and trimmed to the newest ~32 KB:

| Line | What it settles |
| --- | --- |
| `activity.create restored=…`, `activity.destroy finishing=… changingConfig=…` | Whether a window was rebuilt around a surviving process (handover) or the process was started again (sessions gone) |
| `activity.start awayMs=…`, `activity.stop` | How long the app was in the background when a connection died |
| `network.available` / `network.lost` | Whether the network changed under the session |
| `connect.start` / `connect.ok` / `connect.fail` | What was attempted, and the ports and platform it settled on |
| `channel.ended code=…` | The exec channel ending — the one clean signal of a far side that went away |
| `reconnect.attempt n=…` / `reconnect.exhausted` | Every automatic retry, with the reason it was started |
| `probe.start` / `probe.done alive=…` | The liveness check below, and its answer |
| `update.check channel=web` / `channel=none` | Whether the updater's API channel is still answering, or the release page is carrying the check |
| `session.adopt` / `session.handover` / `session.stop` / `service.*` | Which of the four things ended the connection: the operator, a handover, a task removal, or the service |

It carries no conversation, no session content and no device book — only that a
connection did something at a time — which is what makes it safe to hand over. It
leaves the device through the share sheet: **long-press the sync control** in the tab
bar. That is the only way out of a release build, and it is why the log is text.

### The probe is debug-only, and that is a security boundary

**It used to be reachable in a release build, and that was a real hole.** The
launcher activity has to be `exported="true"`, so *any* installed app — not just
adb, and without root — can start it with extras of its own choosing. With the
probe ungated, those extras were reachable too:

| Extra | What a hostile app got |
| --- | --- |
| `probeUseAppKey` | This app authenticates with **its real private key**, to whichever host the caller names |
| `probeCommand` | An **arbitrary command** run on that host, under an authentication the far side believes is this app |
| `probeKeyFile` | A private key read from any path the caller names |

`CryptoProbe.requested()` now starts with `BuildConfig.DEBUG`, so a release build
ignores the extras however they arrived. The code is still present in a release
APK — `minifyEnabled` is false — and that is fine: what matters is that nothing
reaches it.

**A debug build is still a debug build.** The gate removes the hole from anything
published; it cannot remove it from a debug APK installed for development, because
the probe is the thing that makes that build useful. Treat a debug install as a
development device's build, not as one to carry.

## What was verified, and how

Every one of these was measured on the Redmi itself, not inferred:

| Claim | Evidence from the device |
| --- | --- |
| SSH handshake with a real OpenSSH 9.5 server | `connect … → remote platform: windows` — Ed25519 host key, curve25519 key exchange, public-key auth |
| Host key pinning works | `HOSTKEY AAAAC3NzaC1lZDI1NTE5AAAAI<redacted>…` captured on first use |
| The remote Harness starts | `dsh web: http://127.0.0.1:60136/?token=…` streamed back over the exec channel |
| The port forward binds and carries bytes | `tunnel 127.0.0.1:39231 -> 127.0.0.1:60136`, then `FORWARD_FIRST_BYTES <<HTTP/1.1 401 Un>>` — a real response from the far side, refused for want of the token, which is the fence working |
| The token leaves the address bar | `HTTP_TOKEN status=303 location=./` then `HTTP_ROOT status=200` — the client's own half of the protocol, with a real cookie |
| The document is really the Harness | `HTTP_BODY bytes=35182 looksLikeHarness=true` |
| **WebView loads the remote Harness** | `WEB_TITLE DeepSeek Harness`, `WEB_STATE ready=complete boot=true url=http://127.0.0.1:37177/`, `WEB_TEXT <<探索未至之境 … DeepSeek-V41-Flash>>` |
| The realtime channel connects | `connection lost, retry` console lines appear the instant the session is stopped |
| Teardown reaps the far side | `STOPPED`, and the far side's `dsh web` is gone — checked with `pgrep` over a separate connection |
| The app's own key authenticates | `KEYGEN public=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5<redacted>`, pasted into a real `sshd`'s `authorized_keys` with `PasswordAuthentication no`, then `credential=PrivateKey` and `KEY-AUTH-OK` from the remote |
| Multi-device | three tabs render from the book by name (`box-a`, `box-b`, `box-a (bridge)`) in a screenshot |
| **The whole thing, in use** | This README's verification round was driven from the tablet: an agent running on the PC was reached through the app's tunnel, and the conversation it produced is the record. sshd logged the tablet's own key — `SHA256:<redacted>` — from its Tailscale address, and the `dsh web` serving that GUI is a child of the PowerShell that the tablet's session started |

The protocol's own contract was verified separately against two real machines with
the desktop project's live suite: the readiness line, the token→cookie exchange, the
document load, the 401 fence, a unary RPC returning 200, and teardown leaving no
orphan.

### On the phone, 2026-10-06 (the phone, Android 16, release build)

Six of the checks above were run on a real device, against a Windows host over Tailscale and
a Linux host; the captures are in `.shots/`, which is gitignored because `tools/shot.ps1`
writes there:

- **The theme follows the system** — `cmd uimode night yes|no` plus a relaunch each
  way: dark shell with `#5B9DFF`, light shell with `#2A63CC` (the accent the palette
  test holds to 4.8:1). `phone-dark.png` / `phone-light.png`.
- **Tapping a tab does not connect** — selecting `hp` moved the panel and left it
  idle: no `SessionService` in `dumpsys activity services`, and `logcat` carried the
  touch events and nothing else. `phone-tab-hp.png`.
- **A refused connect is visible and retryable** — red dot, the reason, the
  transcript, TRY AGAIN. `phone-failed.png`.
- **It connects and renders** — green dot, the remote Harness in the WebView, two ssh
  channels per session. `phone-copied-link.png`.
- **The reconnect budget really ends** — airplane mode for 190 s (three 45 s readiness
  timeouts) left **no** `SessionService`: the app stopped trying and stopped the
  service. `phone-budget2.png`. This is the behaviour that was dead while the budget
  was cleared on the way into a reconnect.
- **The Windows launcher picks a `dsh` it can start** — the far-side transcript shows
  `launch node=… script=…\@deepseek-ai\dsh\lib\bin.js exists=True`.

### On the emulator, 2026-11-03 (Pixel Tablet AVD `dsh_tablet`, Android 15)

The pad was not attached for this round, so the window-lifecycle fix was settled on the
AVD instead. It answers the Android question, not the MIUI one:

- **Split screen does not recreate the activity on stock Android.** Entering it from
  Recents put the task in `mode=multi-window` and halved its bounds, and the build with
  the old five-flag `configChanges` kept the same `ActivityRecord`, the same
  `SessionService` and the same far-side `dsh web` process. That is what made the
  "missing `smallestScreenSize`" explanation wrong.
- **A destroying configuration change did end the session.** Changing the system font
  scale (not in `configChanges`) relaunched `MainActivity`; on the old build the service
  disappeared and the app rebuilt its tabs as IDLE from the book — the reported
  disconnect, reproduced without a pad.
- **The registry survives it.** With `Sessions` in place, the same font-scale change was
  applied twice: the activity was relaunched each time (`finishDrawing of relaunch` in
  `logcat`), and the tab stayed RUNNING, `SessionService` stayed foreground, the far
  side's `dsh web` kept its pid, and the page reloaded from its cookie. Split screen also
  kept the connection, and × stopped the session and the service. The emulator ran the
  debug build, because the probe is what puts the app's key on this machine; the
  lifecycle code under test does not differ between build types.

Not settled on a device, and why:

- **The forward's origin** — a tab must not render another tab's port. Triggering it
  needs a page-initiated link to *another* loopback port; the Harness UI has none, and
  `input tap` is refused by MIUI on this phone. Covered by construction only.
- **The renderer dying** — `adb shell kill` on the WebView's sandboxed process answers
  `Operation not permitted`, so it has to happen naturally under memory pressure.

### On the emulator, 2026-11-27 (terminal, Pixel Tablet AVD, Android 15, release build)

The terminal was driven end to end from the release APK against a real `sshd` on the
build machine — a temporary ordinary account on host loopback (`10.0.2.2` from the
emulator), with a password and no key — and every claim was read off the screen:

| Step | What the screen showed |
| --- | --- |
| Long-press the machine → **Terminal** | the no-key form first: *"This machine has no SSH key on it yet, so it needs a password."* — not a failed connect |
| After the password | a live `PowerShell 7.6.10` prompt in the tab, in a pty, with the tab marked `·T` |
| `echo terminal-ok` | the command echoed with its output under it, and a new prompt |
| `ping -t 10.0.2.2`, then **Ctrl** + `c` | the running command stopped with `Control-C` and the prompt returned — the latched Ctrl reached the pty as `0x03` |
| The `pi` / `opencode` buttons | greyed out: the account does not have either program, and the probe said so |
| **Web** | the Harness panel with CONNECT, the tab still marked `·T`, and the shell alive |
| Long-press → **Terminal** again | the same shell, scrollback intact — no second session, no password |
| **Close** | the panel again, marker gone — the shell ended and nothing else did |
| With the soft keyboard up | the preset row and the key bar sat **above** the keyboard (the IME inset) |

The screenshots are `.shots/terminal-echo.png`, `.shots/terminal-ime.png`,
`.shots/terminal-ctrlc.png` and `.shots/terminal-closed.png` (kept out of the
repository by `.gitignore`, like the other capture runs).

## When the remote server ends by itself

The whole client rests on one assumption: while the SSH session is up, so is the
Harness behind it. **That assumption is false**, and this is the failure it hides. The
far side's profile is configured `patchReload: live`, so an agent that edits a plugin —
an ordinary thing to ask it to do — makes the Harness restart itself mid-turn.
Measured:

```
23:29:15  profiles/web/cordis.patch.yml written    ← the agent toggling a plugin
          the Harness exits; sshd logs no disconnect at all
          the interface sits in "connection lost, retry #50"
```

Nothing in the connection reported a problem. The tab went on claiming to be running,
the forward pointed at a dead port, and a turn that could never finish looked like a
turn that was still going.

Three things fix that, and the third is what makes the first two worth having:

1. **The remote program reports what it resolved** — which `node`, which script,
   whether it exists, and the working directory — to stderr, before it starts anything.
   Two launches that are equivalent at a prompt behave differently once PowerShell is
   spawned by sshd with redirected pipes, and when the server then fails the transcript
   otherwise says only *that* it failed:

   ```
   launch node=C:\Program Files\nodejs\node.exe
   launch script=…\@deepseek-ai\dsh\lib\bin.js exists=True
   ```

2. **A dead server is noticed.** `watchUntilEnded` polls the exec channel, which closes
   when the remote program does. JSch offers no callback for it, and the alternative is
   to wait for output that will never arrive.
3. **Then it reconnects by itself**, within a bounded budget, and says so:

   ```
   The server on build-host stopped (exit code 1).

   Starting a new one — attempt 1 of 3…
   ```

Silent recovery would be worse than the failure here. The conversation the operator was
watching has ended and they need to know that, rather than wonder why the answer never
came. Three attempts, cleared by any successful connect, so a machine that restarts
once an hour is not treated as one that keeps dying — and a server that dies on every
boot is not restarted in a loop on someone else's machine, from a phone in a pocket.

Pressing **×** cancels the watcher, so a tab you disconnected stays disconnected.

### What the last round of fixes could not be settled without, and how

Six of them are about work that only happens when a coroutine is cancelled, an activity
is destroyed, a service is restarted or a renderer dies — none of which a JVM unit test
can produce, and the phone was not attached for that round. They are written down as
**device checks** rather than left implied, because each is a check someone can run in a
minute and none of them is visible from the build machine:

| Fix | The device check that settles it |
| --- | --- |
| A cancelled connect stops its session | Connect to a slow host (the host-key exchange and the readiness line are the two long waits), tap CONNECT on another tab while the first is still starting, then `pgrep -af 'dsh web'` on the far side. One process, not two. |
| …and again when the tab is removed | Long-press the tab mid-connect, Remove, then the same `pgrep`. |
| A recreated window adopts its sessions | Change the system **font scale** while connected: it is not in `configChanges`, so the activity is relaunched. The tab must stay RUNNING, the far side's `dsh web` must keep its pid, and the page must reload from its cookie. Then press Back out of the app: the finishing destroy must stop everything — no `SessionService` in `dumpsys`, and `pgrep -af 'dsh web'` on the far side finds nothing. |
| The service survives a reconnect | Kill the remote server (or write the plugin that restarts it) and watch `adb shell dumpsys activity services dev.dshtabs` across the retry: the service and its notification must stay up for the whole backoff, not disappear and come back. |
| The keystore is off the main thread | Start a method trace around a connect with a key present and check that `EncryptedSharedPreferences` / `MasterKey` / `Keys.credentialFor` are not on the main thread. On a device with a hardware-backed keystore the decrypt is also slow enough to see as a stalled frame on the CONNECT tap. |
| The app survives a dead renderer | Load the remote page, kill its renderer (`adb shell ps -A` for the `sandboxed_process` of this app, then kill that pid), and confirm the app does not restart and the other tabs keep their sessions. |

One of them **is** settled on the build machine, and it is the one this file calls the
reason `HostKeys.kt` exists: `TrustOnFirstUseTest` drives `TrustOnFirstUse.check`
directly — accept an unknown host and report its key, accept a pinned key without
reporting it again, refuse a changed one — with no device, no session and no socket. It
had no test at all before that round, which the suite's own count makes plain: 18
checks then, 28 now.

## The channel that was read to the readiness line and then abandoned

A tab that connects, loads the interface, and then dies eleven seconds later — every
time — with a transcript that says only:

```
[16:01:59] connect operator@…:22
[16:01:59] remote program: powershell
```

The line that settles it is the watcher's own state:

```
alive=false session=true channel=false status=-1
```

The SSH session is healthy. **Only the exec channel closed** — and on the far side the
`dsh web` it started is still running, still listening, with nothing attached to it.
Calling that "the server stopped" was the wrong reading, and it is what the code did,
once per reconnect.

The cause is in `awaitReady`. Its two reader threads exist to find the readiness line,
and they exited as soon as they found it (`while (!done.get())`) while the far side kept
writing — model-list lines, plugin chatter, the Harness's own log. The channel then
closed with the session still up, and JSch said nothing about it at the session level.
Whichever end gives up first inside JSch, the observable rule is the same: **an exec
channel has to be read for as long as it exists.**

So `done` no longer ends the readers; it ends only the *parsing*:

```kotlin
while (true) {
    val read = stream.read(buffer)
    if (read < 0) break
    if (done.get()) continue        // keep the channel moving
    …
}
```

Measured after the fix, on the host that reproduced it: one SSH login in 70 seconds,
against one every eleven before.

## The 431 that a valid token cannot fix

The interface failed to load with `net::ERR_HTTP_RESPONSE_CODE_FAILURE`, while the token
in that very URL was demonstrably good — `curl` through the same forward answered
**303** — and the server's request log had nothing for the navigation at all. Nothing
arrived, so nothing could be logged: Node answers **431 Request Header Fields Too Large**
before the request handler runs.

The header that grows is `Cookie`. The Harness names its cookie per forwarded authority
(`dsh-auth-<hash of host:port>`), and every reconnect forwards a **new** loopback port,
so each session leaves a 30-day cookie behind. Browsers key cookies by host and ignore
the port, so every one of them rides on every request, and past Node's 16 KB default the
server refuses before it reads the token:

```
$ curl -H "Cookie: dsh-auth-test=<20 KB of x>" 'http://127.0.0.1:<port>/?token=…'  → 431
$ curl -H "Cookie: a=b"                        'http://127.0.0.1:<port>/?token=…'  → 303
```

**The first fix emptied the whole jar, and that was too blunt.** `CookieManager` is one
jar per process, shared by every WebView, so a cleanup made for one tab signs the others
out: their pages keep drawing, but their next request carries no credential — and an
adopted tab, whose page is the origin rather than the token URL, has no entry ticket
left to mint a new one. The desktop client rejected the same trade-off for the same
reason ("The cookie jar outgrew the header limit" there); WebView below the
multi-profile API offers no per-tab partition to copy.

What can be local is the **deletion**, because the cookie's name carries its authority.
The Harness derives `dsh-auth-` + base64url(SHA-256(`host:port`)), so this client
derives it too (`AuthCookies`), and a reconnect's new port makes every cookie but the
ones belonging to a running session dead by definition. Those are deleted:

- **before a connect**, right after the tab's previous session stops — the next page is
  an SSH handshake and a `dsh web` start away, so the deletion lands before the first
  request reads the jar;
- **before a page is created**, for a jar inherited from a previous launch;
- **on a main-frame 431** — and only when the header is still over 8000 characters with
  nothing dead left to remove is the shared jar emptied, which is the old behaviour kept
  as a last resort rather than the first move. The reload happens once per URL, so a
  431 that was never the jar ends on the WebView's error page instead of reloading for
  ever.

`AuthCookiesTest` compares the derived name with a vector produced by
`dsh-client-connection`'s own `cookieName` — the derivation, not this implementation —
so an encoding change on either side fails the build rather than deleting nothing.
`CookieJarTest` reads `MainActivity.kt` to hold the order (stop, prune, load; prune
before the whole-jar clear). The platform half is `CookieJarDeviceTest`, an instrumented
test: measured on the API 35 `dsh_tablet` AVD on 2026-11-23, a `Max-Age=0` replacement
removed the dead `HttpOnly` cookie and left the live one — the one behaviour a JVM test
cannot answer. It runs on an emulator because `connectedDebugAndroidTest` installs a
debuggable build, and the pad never gets one.

**Measured end to end on the pad, 2026-11-23** — OPPO OPD2515, Android 17, WebView
144, the release build with one `Log.i` added for the measurement and nothing else
changed. With two tabs connected the jar held two cookies (454 characters); a
reconnect of the first logged `before=454 dead=1 live=1 after=226`, so the other tab's
cookie survived by name while the stopped tab's went. Both tabs then reloaded the
whole Web Harness from an adopted page — the origin root, no token — which is the
cookie doing the authenticating. Three single-tab reconnects logged `before=226 dead=1
after=0` each instead of 226, 452, 678: the pile never forms.

It became reachable after the `0.2.1-rc.3` update: the cookie naming that carries the
forwarded port is what makes the jar grow by one cookie per reconnect instead of staying
at one. That the two coincided is measured; that the naming is what changed in that
version is the reading of the code, not of its history.

## Two JSch settings that are not what their names say

Both were in the code, both read as ordinary, and neither is:

- **`ServerAliveInterval` is milliseconds**, while OpenSSH's option of the same name is
  in seconds. `put("ServerAliveInterval", "20")` asks for a keepalive every 20 ms —
  fifty a second, which is a flood rather than a keepalive.
- **`Session.timeout` is not a connect timeout.** JSch applies it as the socket's
  `SO_TIMEOUT` for the whole session, so a session that is idle by design — which this
  one is between UI requests — disconnects itself that many seconds after its last
  byte. The handshake is bounded by `connect(…)`'s argument; liveness is the keepalive's
  job.

## The connect attempt that nobody owned

The teardown contract above is stated in terms of a session someone is holding. This is
the case where **nobody is**, and it is the worst version of the failure, because the
far side is left holding a port with no client anywhere that knows it exists. Reported
from review rather than from use, which is worth saying: the leak is silent from the
phone, and only the machine on the other end can see it.

A connect is a `lifecycleScope` coroutine that suspends inside `RemoteSession.open`,
and there used to be **one** `connectJob` field shared by every tab. A second connect —
CONNECT on another tab, or an automatic reconnect — cancelled it, so a connect already
in flight was cancelled *after* it had opened an SSH session, a forward and a remote
`dsh web` and *before* the continuation that assigns `tab.session` could run. A
cancelled coroutine discards the value it was about to return, so the session was
garbage with no reference to it anywhere: not stopped, not reaped, not even visible.
Three ordinary paths reached it — a CONNECT on a second tab, `stopEverything()` on
back, and the activity's own `lifecycleScope` at destroy.

Three statements fix it, and each is load-bearing:

1. **A token per attempt**, held by the tab, so a result can be recognised as belonging
   to an attempt that no longer owns anything. The job cannot answer that question:
   cancelling a job says nothing about what the cancelled work has already done.
2. **Every suspension point re-checks**, and the check is identity — `tab.attempt ===
   attempt` **and** `tabs.getOrNull(index) === tab`. A tab removed from the book keeps
   its token and a tab taken over by a newer attempt keeps its identity, so neither
   half implies the other.
3. **A `finally` that stops whatever the attempt opened**, if the tab never took it.
   This is the one that actually closes the leak: a `RemoteSession` that comes back to a
   cancelled coroutine is stopped by the attempt that opened it, at the last moment
   anything in the process still knows it exists.

The `finally` only helps when the result comes back. `RemoteSession.open` runs its
connect in `withContext`, and a cancellation observed at that boundary discards the
`SessionStart.Ok` value *after* the block has returned it: the block's own
`catch (CancellationException)` never runs, `opened` in `startSession` stays null, and
the `finally` above had nothing to stop. That window was closed in the same change as
this note: the session and channel are registered as they are created
(`OpenedResources`), and an outer `finally` in `open` releases them when the result was
not delivered. Ownership is the resources', not the result's.

Removing a machine takes its attempt with it (`Tab.stop()` cancels the coroutine before
dropping the tab), because that path had a second failure stacked on the first: the
connect outlived the tab, and its success path ran `SessionService.start(…)` for a tab
no UI could reach. The watchdog that would eventually have noticed then called
`stopTab(tabs.indexOf(tab))` with `-1`, and `stopTab` returned without doing anything —
so the far side kept a `dsh web` for the life of the process. A cancelled attempt also
used to leave its tab saying `STARTING`, which offers **no CONNECT button**
(`renderPanel` hides it), so × was the only way out of a tab that was doing nothing.

**What is not verified:** none of this has been run on a device. Everything above is
reasoning over the code plus the fact that the suite compiles and passes, and the check
that would settle it is on the far side rather than the phone — see
[What the last round of fixes could not be settled without](#what-the-last-round-of-fixes-could-not-be-settled-without-and-how).

**The activity used to own its sessions, and that is what split screen found.** A destroy
that is *not* `isFinishing` used to leave the sessions running inside a `tabs` list that
was thrown away, so both possible readings were wrong: stopping them — the change that
made the panel and the shade agree — turned every recreate into a disconnect, and keeping
them there left a connection no UI could reach. The cost was written down as a known gap:
**sessions belonged to the window rather than to the process.**

They belong to the process now: `Sessions` is the registry, `onDestroy` hands over when
the window is being replaced instead of finishing, and `onCreate` adopts before the first
render. [Split screen](#split-screen-and-the-session-that-outlived-the-window) records
what changed the direction of that fix — the missing `smallestScreenSize` was not the
cause — and the window configuration list is now complete anyway, which keeps a resize
from costing even the page reload. What is still outside it is the system-wide set —
**font scale**, `locale`, `layoutDirection`, `mcc`/`mnc` — and those still recreate the
activity; they no longer end a session, they reload its page. See [Known
gaps](#known-gaps).

Two consequences of destroying with a connect in flight, both closed in the same change:
a cancelled attempt's `finally` still runs, and cancelling a coroutine cannot stop a
block that has already begun, so it is told the window is gone before it paints one; and
because the key dialog's buttons now run in coroutines that suspend on the keystore, a
dialog can be dismissed or the activity destroyed while one is waiting — the one path
that could still ask a dead activity for a string and then show a toast from it.

The same review turned up the service being dropped at the worst possible moment. The
watchdog stops the tab and *then* starts the retry, and `stopTab` stopped the foreground
service on the way through — so for the single-tab case the process was unprotected for
the whole backoff, which is precisely the window this service is for. The service is now
kept while any tab still has reconnect budget, and stopped when the budget is spent or
the tab really is idle. Pressing **×** clears the budget, so a cancelled retry does not
hold a foreground service and a notification up for ever.

## Split screen, and the session that outlived the window

Reported from use: on the pad, putting the app into **split screen** disconnected it and
the panel was back to CONNECT. Nothing had failed — no step had errored — because the
client had ended the session on purpose.

The first guess was a missing configuration. Entering split screen shrinks the window,
and this activity declared `orientation|screenSize|screenLayout|keyboardHidden|uiMode`.
`smallestScreenSize` and `density` were not in that list, and Android's rule is exact: a
configuration an activity does not list destroys and recreates it. That would run
`onDestroy`, which stopped every session because the activity owned them, and the next
`onCreate` rebuilt every tab as IDLE from the book. It was a tidy explanation and it was
**wrong**, which the emulator settled in a few minutes:

- On a stock Android 15 tablet image (the `dsh_tablet` AVD), entering split screen from
  Recents put the activity in `mode=multi-window` and resized it — and the build with
  the *old* five-flag list survived it: the same `ActivityRecord`, `SessionService`
  still foreground, and the far side's `dsh web` still the same process. A resize is
  not a recreate on this platform; the missing flag was not the cause.
- The destroy path itself is real, and was reproduced by changing the system **font
  scale** while connected. That is a configuration the activity does not handle, and
  the old build lost the connection exactly as reported: the foreground service
  disappeared and the next window rebuilt every tab as IDLE from the book.

So the failure is not "split screen changes a configuration". It is the older one this
file had already written down as a known gap: **the session belonged to the window**, so
any recreate ended it. An OEM's split-screen implementation is one of the things that
can recreate a window, with or without a configuration change, and no `configChanges`
entry can stop a relaunch the OEM performs for its own reasons.

The fix is the one the gap named: **sessions belong to the process now.** `Sessions` is a
small registry of live `RemoteSession`s keyed by device id. A destroy that is not
`isFinishing` — a configuration change, an OEM relaunch, a split-screen reparenting —
hands every open session to it instead of stopping it, and cancels any connect still in
flight rather than trying to carry a coroutine across. The next `onCreate` adopts what it
finds before the first render, so the tab is RUNNING with no CONNECT and no second
`dsh web`. A finishing destroy (Back out of the app) still stops everything, and so does
×, because `Tab.stop` takes the registry entry with it.

The page is the one thing that cannot be carried over: a WebView belongs to its activity,
so an adopted tab builds a new one. Its URL is the **origin root**, not `session.url`,
because the token in that URL is a one-time entry ticket and the first load spent it.
What still authenticates is the cookie that load left in the process-wide jar, on the
same origin. So the connection, the forward and the far-end program survive; the page
reloads, and whatever was on it does not. That is a page reload rather than a
disconnect, and it is what "no reconnect" can mean without moving a WebView between
activities, which Android does not support.

Two smaller pieces went in with it and are worth naming:

- The **window configuration list** grew to every configuration a window can have —
  `smallestScreenSize`, `density`, `navigation` and `colorMode` joined the five. It is
  not the fix. It is what keeps a split-screen or display change from rebuilding the
  page at all on a platform that does recreate for one; `WindowConfigTest` pins it.
- `stopServiceIfIdle` reads the registry as well as the tabs. After a handover the tabs
  no longer point at the session and the coroutines that would have called it are being
  cancelled, so the old reading would drop the foreground service under a live
  connection.

**Verified on the emulator, not on the pad:** the pad was not attached for this round.
With the registry build, a font scale change relaunched `MainActivity` twice; both times
`SessionService` stayed foreground, the far side's `dsh web` kept its process id, the
tab stayed RUNNING, and the page reloaded from the cookie. Split screen also kept the
connection, and × stopped it. What a stock image cannot answer is whether MIUI's own
split-screen implementation takes the recreate path this registry survives or kills the
process, which no in-process fix survives. The check that settles it is one drag and two
looks: connect, note the far side's `pgrep -af 'dsh web'`, enter split screen, and
confirm the tab still says RUNNING and the pid is unchanged.

### Coming back to the front is the moment to ask

The registry answers "was the window rebuilt?", not "is the connection still there?".
Between those sit the two things a phone does that no window callback reports: it leaves
the network, and it freezes a process that is not in front. Both leave JSch's own flags
saying *connected* — `session.isConnected` is a local boolean, not a round trip — so the
app used to sit on RUNNING until the keepalive gave up, which is up to three missed
intervals (60 s), with a page that never finished reloading and nothing to read.

Reported from use, 2026-11-25: on the pad, during split-screen and app switching, the
page reloaded and the app had repaired itself — correctly, by the watchdog — but nothing
anywhere recorded *why* the connection had gone (the connection log above was added in
the same round for exactly that). What was missing on the client side was a question.

So the app now asks the WebView's question after any moment that could have changed the
answer: **one HTTP request through the forward**, and any status at all (200, 303, 401)
proves both halves — the local forward is bridging and the far side has a listener. A
refusal or a timeout means it is dead, and the tab takes the watchdog's own path:
`stopTab(keepService = true)` then `reconnect(…)`, with the reason
"nothing answered on its forwarded port". It runs on `onStart` when the window was
actually away, and on the platform's network-available callback, debounced to once per
five seconds so a network change that also brings the app forward is one probe rather
than two.

**What this does not fix.** A reconnect still starts a *new* `dsh web`, so the page
reloads and whatever was running on the far side dies with the old one. The probe makes
the dead period short and the reason recorded; making the connection survive it is the
harness-reuse change in the known gaps.

## Known gaps

- **Doze will eventually stall a session.** A foreground service keeps the process
  out of the cached state — which is what otherwise *closes the TCP sockets* — but
  Doze suspends the whole device's network and the exemption that lifts it is a
  Play-policy matter an SSH tunnel is not on the list for.
- **`specialUse` foreground service type.** It is the only type with no runtime
  prerequisite, and it is reviewed when an app is submitted to Play. For a
  sideloaded personal build that is irrelevant; for a Play release it is a question
  to answer first.
- **The port lives on `127.0.0.1` only.** Loopback is not app-isolated, so another
  app on the phone can reach the forwarded port. It is the library's forward, so
  nothing here can change it beyond what the Harness itself does — and it is the
  reason the URL carries a token at all.
- **A Windows remote with linked profile plugins can fail before it announces a URL.**
  `dsh` resolves every profile link with `realpathSync.native`, which can answer
  `UNKNOWN/-4094` for a junction inside an sshd logon session — and the boot dies
  *before* the readiness line, so the client reports "the Harness never announced a URL"
  while the far side's console blames a plugin that is installed. Measured on the build
  machine: 4 failures out of 4 over ssh against 0 from an interactive shell in the same
  minutes. It is not a one-off: `dsh` 0.2.1-rc.3's own update reinstalled the `web`
  profile and re-created the very links that had been replaced by real directories. The
  workaround on that machine is `.dsh/sync-web-profile.ps1` — the profile holds copies,
  and the script refreshes them after a plugin edit. The durable fix belongs in the
  boot: skip a link that will not resolve, and say which.
- **The desktop client's Windows branch has converged, and the parity test is what
  found the gap.** This client resolves `node` itself, reports what it resolved, and
  watches the child for 60 seconds so a `dsh` that exits without announcing a URL
  arrives as a transcript line instead of a wait that never ends. The desktop client
  once did none of that — it handed the `.cmd` shim straight to `Start-Process` and had
  no watchdog, so the same failure there was the hang this file's own section
  documents. It has since adopted all of it, and the two Windows programs are now
  **byte-identical**; the parity test asserts equality rather than the fragment list
  it used for as long as they differed.

  Both clients have now been run against a real Windows host — the build machine, which
  is the same machine `box-b` stood in for. What that round cost is written down above:
  the profile-link failure, the 431 behind a valid token, and the abandoned channel.
- **A Windows remote can keep its `dsh web` after the client disconnects — now repaired by
  the next launch.** Measured on the build machine through the emulator: after × the tab
  went IDLE and `SessionService` stopped, but the far side's `node … dsh web --no-open
  --port 0` was still running minutes later. The POSIX path reaps (the verification table
  above), so the difference is the Windows launcher: its remote script waits on stdin and
  is meant to `taskkill` the child in a `finally`, and that finaliser did not run here.
  What that was hiding showed up on 2026-11-25: a leaked Harness still held the kernel
  write lease of every Session it had open, so the next connection — which starts a
  *new* Harness on a new port — could not open those Sessions at all
  (`session/writer-held`, the UI's "当前会话已被占用…"). Two Harnesses over one DSH home
  can never share a Session's single writer, so the Windows program now records what it
  started (`%LOCALAPPDATA%\dsh-tabs\remote-harness.json`: the launcher's pid and the
  Harness's) and the **next launch reaps that record before it starts anything**, killing
  a pid only while it still carries the identity the launcher gave it. The teardown on a
  clean disconnect is unchanged, and the record is removed by the launch that wrote it.
  Verified against a fake shim and a fake `bin.js` (no real DSH home involved): the second
  launch kills both processes of a stale first one, takes the record over, and cleans up
  after itself. The statements are byte-identical to the desktop copy, which is what
  `RemoteParityTest` checks.
- **Sessions live in the process, so a process death still drops them.** A window that is
  recreated — a configuration change, an OEM relaunch for split screen — hands its
  connections to `Sessions` and the next window adopts them: the SSH session, the forward
  and the far side's `dsh web` survive, and only the page reloads. What no in-process
  registry survives is the process being killed. Then the connections end with it,
  `onCreate` starts from the book as IDLE, and the operator connects again. Nothing in
  this client can change that without a reconnect, which would start a *new* `dsh web`
  and lose the conversation that was on the far side.
- **A reconnect always replaces the far side's Harness.** Automatic reconnects (the exec
  channel ending, or the liveness probe finding nothing on the forwarded port) start a
  fresh `dsh web` on a new port, so the page reloads to the Harness and anything running
  on the far side at that moment ends with the old server. The liveness probe narrows
  the dead window and the connection log records why; making the connection *survive* a
  drop needs the far side to outlive the SSH connection and publish its URL for the next
  connect to attach to — a change to the launch protocol in both clients, which is not
  done.
- **A dead renderer leaves its tab asking.** One renderer serves every tab, so an
  out-of-memory in one remote page ends that page for all of them — the app now
  survives it (`onRenderProcessGone` returning `true` is what used to kill the
  process) and the SSH session is untouched, but the page is not rebuilt on its own.
  The tab says what happened and offers Try again, deliberately: a page that killed a
  renderer once will do it again, and an automatic loop is worse than a button.
  Nothing here can stop the *page* from being the thing that exhausts memory.
- **A terminal's scrollback does not survive a window recreation.** The shell does:
  it lives in `Terminals` — the same registry idea as `Sessions` — so a split-screen
  relaunch comes back to a live shell. What cannot outlive the activity is the WebView
  that renders it, so the screen comes back empty; the process, the pty and everything
  running in it are untouched.
- **A terminal always renders dark, in both themes.** The shell around it follows the
  system setting; xterm's palette is the desktop client's and is deliberately the same
  in both modes. What an operator reads on a terminal — a diff, a build log — is
  written for a terminal, not for a UI theme.
