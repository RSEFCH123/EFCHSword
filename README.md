<p align="center">
  <img src="logo/sword3.0.png" alt="EFCHSword" height="150">
</p>

<h1 align="center">EFCHSword</h1>

<p align="center"><strong>Windows 平台驱动级系统管理工具</strong></p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/平台-Windows%207%2B%20%2F%20Win10%2B%20驱动-blue">
  <img alt="Mode" src="https://img.shields.io/badge/运行模式-R0%20%2F%20R3-cyan">
  <img alt="Version" src="https://img.shields.io/badge/版本-EFCHSword%20%2F%20EFCHSwordNeo-orange">
</p>

<p align="center">
  <a href="#简介">简介</a> ·
  <a href="#两个版本">两个版本</a> ·
  <a href="#版本对比">版本对比</a> ·
  <a href="#核心特性">核心特性</a> ·
  <a href="#功能一览">功能一览</a> ·
  <a href="#实验性功能">实验性功能</a> ·
  <a href="#系统要求">系统要求</a>
</p>

---

## 简介

EFCHSword 是一款强大的 Windows 平台驱动级计算机管理工具，提供**进程、窗口、文件、自启动、服务、注册表与进程行为**的全方位管理能力。

工具支持两种运行方式：

- **驱动模式（R0）**：加载 `EFCHKernelDriver`，进行内核级操作
- **无驱动模式（R3）**：不加载驱动，纯用户态运行

## 特别感谢

感谢 [![KswordDEV/Ksword](https://img.shields.io/badge/KswordDEV/Ksword-%23333?style=flat-square&logo=github&logoColor=white)](https://github.com/KswordDEV/Ksword) 提供UIACCESS、HVM等相关方面的技术支持

## 两个版本

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="logo/sword3.0.png" alt="EFCHSword" width="300"><br><br>
      <strong>EFCHSword</strong><br>
      基于易语言（E）编写<br>
      极致自我保护 · 最强暴力操作
    </td>
    <td align="center" width="50%" valign="top">
      <img src="logo/swordneo.png" alt="EFCHSwordNeo" width="300"><br><br>
      <strong>EFCHSwordNeo</strong><br>
      基于 Qt 编写<br>
      现代美观 UI · 更优视图体验
    </td>
  </tr>
</table>

两个版本共用同一套 `EFCHKernelDriver`，驱动级功能完全一致，仅在界面形态与对抗强度上有所侧重。

## 版本对比

| 特性 | EFCHSword（易语言） | EFCHSwordNeo（Qt） |
| --- | --- | --- |
| 核心驱动 | EFCHKernelDriver | EFCHKernelDriver |
| 核心功能 | 完整驱动级功能 | 完整驱动级功能 |
| UI 界面 | 经典实用 | 现代化，更好的视图体验 |
| 自我保护能力 | 极强 | 标准保护 |
| 暴力操作程度 | 极强 | 标准 |
| 适用场景 | 极端环境对抗、底层强杀 | 日常管理、高效操作 |

## 核心特性

### Fake 模式：面向 Rootkit 的对抗

被 Rootkit 的针对性对抗困扰？Fake 模式是一种专为对抗而生的特殊启动方式，可在一定程度上对抗 Rootkit 与针对性病毒。

| 模式 | 启动方式 | 说明 |
| --- | --- | --- |
| 普通模式 | `EFCHSword.exe` | 默认启动，提供 Ob 进程保护 |
| Fake 模式 | `EFCHSword.exe -fake` | 强化对抗模式，启用下列全部能力 |
| FakeSafe 模式 | `EFCHSword.exe -fakesafe` | Fake 模式的兼容版本，在部分环境下兼容性更好 |

Fake 模式在普通模式基础上额外启用：

- 关键进程保护
- Ob 进程保护
- 对抗内核 `NtTerminateProcess`
- `PPL_System` 保护
- 自动隐藏进程
- 自我文件保护

### Storport 级扇区读写

支持 Storport 级扇区读写，可突破绝大多数还原软件与 DiskHook，绕过上层过滤驱动，直达存储栈底层，让你夺回硬盘的真正控制权。

## 功能一览

### 进程管理

- 实时查看所有进程
- 终止任意进程（驱动级）
- 暂停 / 恢复进程执行
- 进程优先级调整
- DLL 加载管理
- 进程窗口管理
- 进程线程管理
- 重置 PID
- 进程保护

### 窗口管理

- 查看所有活动窗口
- 强制关闭窗口
- 窗口置顶 / 取消置顶
- 窗口隐藏 / 显示

### 文件管理

- 高级文件浏览器
- 文件提取与保护
- 强制删除 / IRP 驱动级删除
- 文件内容管理
- 集成 Explorer 右键菜单
- 文件占用分析
- 文件属性管理

### 系统管理

- 启动项管理（启用 / 禁用）
- 系统服务管理
- NT 驱动安装与调试
- PPL 设置

### 安全监控

- 实时进程行为监控
- 文件操作追踪
- 注册表变更监控
- 网络活动监视

### 工具与注册表

- 注册表编辑器
- 注册表项的查看 / 新建 / 删除 / 管理
- 快速关机
- PC 配置信息
- Windows Update 设置
- 文件数据读取器
- DiskHex

### Windows NT 内核控制

- 驱动查看
- 驱动卸载器

## 实验性功能

> 有趣 · 危险 · 强大

| 功能 | 说明 |
| --- | --- |
| 多色彩蓝屏 | 重新定义系统崩溃的视觉表达，甚至可以彩色蓝屏 |
| SudoForWindows | 让普通程序无视文件权限，类 Unix sudo 的 Windows 实现 |
| 禁用蓝屏 | 让系统不再蓝屏，在极端场景下维持持续运行 |
| 关闭 CPU | 让整个屏幕冻结，极致的系统级控制能力展示 |

## 系统要求

| 运行模式 | EFCHSword | EFCHSwordNeo |
| --- | --- | --- |
| 驱动模式（R0） | Windows 7 SP1 及以上 | Windows 10 及以上 |
| 无驱动模式（R3） | Windows 7 及以上 | Windows 10 及以上 |

## 注意事项

> [!WARNING]
> EFCHSword 使用驱动级操作，实验性功能具有高度危险性，请谨慎使用。开发者对因使用本软件导致的任何问题不承担责任。

## 相关项目

| 项目 | 说明 |
| --- | --- |
| [EFCHSword](https://github.com/RSEFCH123/EFCHSword) | 基于易语言开发，极致的自我保护与暴力对抗版本 |
| [EFCHSwordNeo](https://github.com/RSEFCH123/EFCHSword) | 基于 Qt 开发，拥有现代化 UI 与优质视图体验的版本 |
