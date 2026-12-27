<!-- auto-mas:i18n
{
  "display_name_i18n": {
    "de_DE": "Windows-Prozessadapter",
    "sv_SE": "Windows-processadapter",
    "zh_TW": "通用 Windows 程序適配",
    "zh_CN": "通用 Windows 进程适配",
    "en": "Windows Process Adapter",
    "ja": "Windows プロセスアダプター"
  },
  "description_i18n": {
    "de_DE": "Verwaltet Windows-Prozesse.",
    "sv_SE": "Hantera Windows-processer.",
    "zh_TW": "通用 Windows 程序適配",
    "zh_CN": "通用 Windows 进程适配",
    "en": "Windows Process Adapter",
    "ja": "Windows プロセスアダプター"
  },
  "tags_i18n": {
    "de_DE": ["Spiel","Prozess"],
    "sv_SE": ["Spel","Process"],
    "zh_TW": ["遊戲","程序"],
    "zh_CN": [
      "游戏",
      "进程"
    ],
    "en": [
      "game",
      "process"
    ],
    "ja": [
      "ゲーム",
      "プロセス"
    ]
  }
}
-->

<h1 align="center">AUTO-MAS · 通用 Windows 进程适配</h1>

<p align="center">将 Windows 游戏或应用登记为托管可以使用的设备。</p>

<p align="center">
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/AUTO-MAS-Project/auto-mas-plugin-game-win-process?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/forks"><img alt="Forks" src="https://img.shields.io/github/forks/AUTO-MAS-Project/auto-mas-plugin-game-win-process?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/commits/main"><img alt="最近提交" src="https://img.shields.io/github/last-commit/AUTO-MAS-Project/auto-mas-plugin-game-win-process?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/graphs/contributors"><img alt="贡献人数" src="https://img.shields.io/github/contributors/AUTO-MAS-Project/auto-mas-plugin-game-win-process?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/AUTO-MAS-Project/auto-mas-plugin-game-win-process/ci.yml?style=flat-square"></a>
  <a href="https://pypi.org/project/auto-mas-win-process-adapter/"><img alt="PyPI" src="https://img.shields.io/pypi/v/auto-mas-win-process-adapter?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/blob/main/LICENSE"><img alt="许可证" src="https://img.shields.io/github/license/AUTO-MAS-Project/auto-mas-plugin-game-win-process?style=flat-square"></a>
</p>

<!-- maintainers:start -->
**主要负责人**　[@DLmaster361](https://github.com/DLmaster361)
<!-- maintainers:end -->

## 功能介绍

以游戏可执行文件的完整路径区分客户端。即使游戏已经退出，托管也能继续使用原来的设备绑定。插件管理进程、窗口和设备占用，游戏内任务与结果判定由对应脚本负责。

## 首次使用

1. 启用插件，在「游戏管理」添加 Windows 进程客户端，选择游戏本体的可执行文件。
2. 需要通过启动器进入游戏时，单独填写启动器路径、参数和工作目录。
3. 把客户端绑定到托管，启动后核对目标窗口。若有多份安装，请检查完整路径。

## 问题反馈

遇到问题或有功能建议，请前往 [AUTO-MAS 主仓 Issues](https://github.com/AUTO-MAS-Project/AUTO-MAS/issues) 反馈。

## 参与贡献

先阅读[插件开发与调试](https://doc.auto-mas.top/developer/plugins/fundamentals/develop.html)。设备发现、绑定与控制见[游戏适配指南](https://doc.auto-mas.top/developer/plugins/game-adapters.html)。插件源码位于 [src](https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/tree/main/src)，SDK 和第三方依赖见 [pyproject.toml](https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/blob/main/pyproject.toml)。历次更新见[更新日志](https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/blob/main/CHANGELOG.md)。

<details>
<summary>开发、测试与发布说明</summary>

### 发行与安装

发行包为 `auto-mas-win-process-adapter`，插件 ID 为 `win_process_adapter`。
适用于 Python 3.12，宿主 SDK 版本须与 [pyproject.toml](pyproject.toml) 中的 `auto-mas-core` 依赖一致。
通过插件市场安装时由宿主提供 core，独立安装时需要提供兼容的 SDK wheel。

在 [PyPI 项目设置](https://pypi.org/manage/project/auto-mas-win-process-adapter/settings/publishing/) 核对可信发布者。
项目名填 `auto-mas-win-process-adapter`，仓库所有者填 `AUTO-MAS-Project`，仓库名填 `auto-mas-plugin-game-win-process`，工作流文件名填 `publish.yml`，环境名填 `pypi`。

默认分支和 PR 按插件声明匹配主仓的 `sdk/v*` 标签，验证构建和安装。手动运行 `publish.yml` 进行双平台严格验收，不上传。发布时，在默认分支的提交上打与 `pyproject.toml` 版本一致的 `v` 标签并推送；GitHub Actions 通过 Trusted Publishing 上传分发包。

</details>

## 关于

### 特别鸣谢

- 感谢 [AUTO-MAS](https://github.com/AUTO-MAS-Project/AUTO-MAS) 开发者提供游戏绑定、设备占用和托管调度支持。

### 贡献者

感谢以下贡献者对本项目做出的贡献

<a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-win-process/graphs/contributors">

  <img src="https://contrib.rocks/image?repo=AUTO-MAS-Project/auto-mas-plugin-game-win-process" />

</a>

### Star History

[![仓库 Star 趋势](https://api.star-history.com/chart?repos=AUTO-MAS-Project/auto-mas-plugin-game-win-process&type=date)](https://www.star-history.com/?repos=AUTO-MAS-Project/auto-mas-plugin-game-win-process&type=date)

### 官方社区

欢迎加入 AUTO-MAS 项目组官方社群！

- QQ 交流群：[957750551](https://qm.qq.com/q/bd9fISNoME)
- QQ 开发者交流群：[1094208135](https://qm.qq.com/q/MJYbfjwScM)
- Telegram：[@AUTO_MAS_top](https://t.me/AUTO_MAS_top)
