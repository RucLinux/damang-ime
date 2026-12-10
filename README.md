# damang-ime
大蟒是用C++开发的一套自研中文输入法，拼音和五笔 86 走同一套引擎。Windows 10/11（x64）走系统输入法，Linux 桌面（含 Deepin）走 Fcitx5，也可以选 IBus。两端的打字习惯和配置项是对齐的。界面上显示「大蟒输入法」。  适合日常写字，也适合五笔录入。全拼、简拼、模糊音都有；选过的词会记在本机，越用越靠前。五笔按 86 简码优先，和拼音词库分开，不会串码。候选条是横排，绿色底是首选，∨ 展开更多，右侧四色点打开设置。皮肤有纸白、夜墨、琉璃。中文默认全角标点，可以出简体或繁体。用户词和调频都在本机。打字效果对标的是微软拼音、微软五笔、微信五笔几个输入法，界面美观大方。  

## 常用操作：

空格上屏首选，数字键 1–9 选词，- / = 或翻页键翻页，Esc 清空
单独按一下 Shift：中文 / 英文
F4：拼音 / 五笔
Shift+空格：全角 / 半角
F9：首选旁边显示全拼或全码，方便练习

## 能做什么

- 全拼、简拼、模糊音；选过的词记在本机，越用越靠前
- 五笔 86，简码优先；拼音词库与五笔码表分开，不串码
- 中 / 英：单独按 Shift；拼音 / 五笔：F4；全角 / 半角：Shift+空格
- 候选条横排，绿色底为首选；∨ 展开更多候选，四色点打开设置
- 皮肤：纸白 / 夜墨 / 琉璃；可输出简体或繁体

## 支持的系统

在这些系统上从源码编译。安装包不能跨大版本通用：deb 在 Debian/Deepin 上打包，rpm 在 Fedora 上打包。

| 系统 | 版本 | 状态 |
|------|------|------|
| Windows | 10（21H2 及以上）、11，x64 | 支持 |
| Ubuntu | 22.04、24.04 LTS | 支持 |
| Debian | 12 及以上 | 支持 |
| Deepin | 25 / 25.1 | 已在 25.1 上安装使用 |

架构按编译机决定：只在x64 下打包，arm装不了。全屏游戏、系统安全桌面不保证可用。个别程序在 Wayland 下的候选条行为跟桌面环境有关。

![候选条](https://github.com/RucLinux/damang-ime/blob/main/0bf6c30c-4427-4ee2-ae62-ad042f1d3ad1.png)
![候选条](https://github.com/RucLinux/damang-ime/blob/main/1a49673e-7e1d-43dc-853d-eb5eca47f466.png)

# 版本更新

## 大蟒输入法 0.1.3（2026-12-10）

本次更新：

- 状态栏改为 英 / 拼 / 五 / 繁 / 全 / 半，不再叠「中86」
- F4 只切换拼音 ↔ 五笔；86 / 98 改到偏好设置里选
- 默认半角数字；Shift+数字出符号；Shift+字母出半角大写英文
- 五笔单码即可出候选并提示后续编码
- 候选条 :: 可正常打开偏好设置
- Firefox 候选条定位更稳

更新方法：下载对应系统的 **0.1.3** 安装包，覆盖安装即可（Linux 装完执行一次 `fcitx5-remote -r`）。

| 系统 | 附件 |
|------|------|
| Windows 10/11 | `Win64-Setup.exe` |
| Deepin / Debian | `damang-ime_0.1.3_amd64.deb` |
| Fedora | `damang-ime-0.1.3.x86_64.rpm` |

```bash
# Deepin / Debian
sudo apt install ./damang-ime_0.1.3_amd64.deb
fcitx5-remote -r

# Fedora
sudo dnf install ./damang-ime-0.1.3.x86_64.rpm
fcitx5-remote -r
```

---

# 大蟒输入法 0.1.2

**更新日期：2026-11-30**

拼音 + 五笔 86 + 五笔 98。支持 Windows、Deepin/Debian（deb）、Fedora（rpm）。

---

## 本次更新了什么（0.1.2）

### Windows
- **兼容 32 位与 64 位应用**：同时提供 x64 / x86 TIP（解决 WPS 等 32 位程序无法加载大蟒的问题）。
- 安装包内含 `x86\` 目录中的 32 位 `damang_tsf.dll`、`ime_core.dll`，并分别注册。
- 五笔 **86 / 98 互斥**（默认 86；设置或 **F4** 切换，不再混用）。

### Linux（Deepin deb / Fedora rpm）
- 版本号统一为 **0.1.2**。
- 五笔 86 / 98 互斥与 Windows 对齐。
- **Fedora GNOME Wayland**：候选条改为走 Fcitx5 classicui，Wayland 下可正常显示候选（外观为系统 classicui 风格）。
- **Deepin 等 X11**：仍使用原来的**自绘漂亮候选条**（同一套源码按会话自动分流，互不影响）。

### 说明
- 同一套源码：X11 → 自绘候选条；Wayland → Fcitx5 classicui。
- 重发 deb 不会把 Deepin（X11）变成 classicui；只有 Wayland 会话才会走新路径。

---

## 怎么更新

请先下载本 Release 对应附件，再按系统操作。

| 系统 | 附件 |
|------|------|
| Windows 10/11 | `Win64-Setup.exe` |
| Deepin / Debian | `damang-ime_0.1.2_amd64.deb` |
| Fedora | `damang-ime-0.1.2.x86_64.rpm` |

### Windows

1. 如有旧版，先在「应用和功能」卸载，或运行旧目录下的 `Uninstall.exe`。
2. **右键 → 以管理员身份运行** 新的 `Win64-Setup.exe`。
3. 装完后关闭仍占用输入法的软件（含 WPS），再重新打开。
4. 任务栏切换到「大蟒输入法」验证；WPS 内也应能出候选。

### Deepin / Debian（deb）

```bash
sudo apt install ./damang-ime_0.1.2_amd64.deb
# 若已装过旧版，可用：
# sudo apt install --reinstall ./damang-ime_0.1.2_amd64.deb
fcitx5-remote -r
```

- 必须带 `./` 路径。  
- `fcitx5-remote -r` 不要加 sudo。  
- 若列表里没有大蟒：用 `fcitx5-config-qt` 添加「大蟒输入法」。

### Fedora（rpm）

```bash
sudo dnf install ./damang-ime-0.1.2.x86_64.rpm
# 已装旧版时：
# sudo dnf reinstall ./damang-ime-0.1.2.x86_64.rpm
fcitx5-remote -r
```

建议安装 [Kimpanel](https://extensions.gnome.org/extension/261/kimpanel/) 扩展，注销重登后便于顶栏切换。  
Wayland 下候选条为 Fcitx5 classicui 样式；可正常选词上屏。

---

## 日常使用（各平台相同）

| 操作 | 说明 |
|------|------|
| 中 / 英 | 单独 **Shift** |
| 拼音 ↔ 五笔86 ↔ 五笔98 | **F4** |
| 全角 / 半角 | **Shift + 空格** |
| 选词 | 空格或 **1–9** |
| 偏好设置 | Windows：`damang_settings.exe`；Linux：`damang-settings` |

---

## 安装与卸载速查

| 项目 | Windows | Deepin / Debian | Fedora |
|------|---------|-----------------|--------|
| 安装 | 管理员运行 Setup | `sudo apt install ./….deb` | `sudo dnf install ./….rpm` |
| 装完 | 语言 → 键盘确认 | `fcitx5-remote -r` | 同上，建议 Kimpanel |
| 卸载 | 应用和功能 / Uninstall | `sudo apt remove damang-ime` | `sudo dnf remove damang-ime` |
| 候选条 | 自绘 | X11 自绘 | Wayland：classicui |

---

## 常见问题

**Q：apt 找不到包？**  
用带路径的本地包：`./damang-ime_0.1.2_amd64.deb`。

**Q：Windows 下 WPS 仍英文？**  
确认已装 **0.1.2**（含 x86 TIP）；完全退出 WPS 后再开；切换到大蟒。

**Q：Fedora 候选条样式和 Deepin 不一样？**  
正常。Wayland 用 classicui，Deepin/X11 用自绘条。

**Q：Fedora 选 GNOME on Xorg 进不去？**  
Fedora 44 官方 GNOME 以 Wayland 为主，不必强切 Xorg；用当前 Wayland + 0.1.2 rpm 即可。
