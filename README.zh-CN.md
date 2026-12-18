# Stardew Mod Doctor

[English](README.md) · 简体中文

一个离线使用的星露谷物语 SMAPI 中文故障诊断助手。V1 的界面、样式、解析器和九条固定规则都在 [index.html](index.html) 中。只需现代浏览器，无需安装程序或启动服务器。

## 使用方法

1. 双击 `index.html`。
2. 用文本编辑器打开日志，全选、复制并粘贴到“SMAPI 日志”输入框。尽量保留第一行和所有空行。
3. 点击“开始诊断”。概览显示首行中的 SMAPI 和游戏版本、各级别计数以及已解析行数。读不到版本时显示“未识别”。
4. 在报告中查看严重程度、日志来源、原因、解决步骤和带行号的原文。行号从粘贴内容的第一行开始计数。
5. 点击“清空”可重置页面。修改输入也会清除旧报告，需要重新诊断。

## 在哪里找到日志

先用 SMAPI 启动游戏并重现问题。按 [SMAPI 的日志位置说明](https://smapi.io/log) 打开以下目录。

| 系统 | 操作和路径 |
| --- | --- |
| Windows（Steam 或 GOG） | 按 Win + R，输入 `%appdata%\StardewValley\ErrorLogs`，回车 |
| Windows（Xbox 应用） | 按 Win + R，输入 `%localappdata%\Packages\ConcernedApe.StardewValleyPC_0c8vynj4cqe4e\LocalCache\Roaming\StardewValley\ErrorLogs`。找不到时尝试上一行路径 |
| macOS | 在访达中选择“前往文件夹”，输入 `~/.config/StardewValley/ErrorLogs` |
| Linux | 在文件管理器的位置栏输入 `~/.config/StardewValley/ErrorLogs` |

如果存在 `SMAPI-crash.txt`，优先打开它，否则打开 `SMAPI-latest.txt`。只需复制文件内容，无需上传。

## 隐私

所有解析和匹配都在浏览器内完成。页面不上传日志，不保存历史，不访问外部服务，也不会读取或修改游戏文件。向社区分享原文前，请检查用户名、本地路径等个人信息。

## 九条规则

所有规则的 `verification` 均为 `verified`。级别和消息关键词必须同时符合，匹配忽略大小写。R05 的两个片段必须出现在同一条消息中。

| ID | 名称 | 允许级别 | 消息包含 | 严重度 |
| --- | --- | --- | --- | --- |
| R01 | 缺少 manifest.json | ERROR / WARN | `doesn't have a manifest.json` | error |
| R02 | 缺少前置 Mod | ERROR / WARN | `requires mods which aren't installed` | error |
| R03 | SMAPI 版本旧 | ERROR / WARN | `older version of SMAPI` | error |
| R04 | 重复 Mod ID | ERROR / WARN | `already loaded from` | error |
| R05 | DLL 缺失或无法加载 | ERROR / WARN | `couldn't be loaded` 和 `.dll` | error |
| R06 | Mod 加载失败 | ERROR | `failed to load` | error |
| R07 | 游戏内容文件缺失或被修改 | ERROR / WARN | `missing or modified content files` | error |
| R08 | SMAPI 有新版 | INFO | `newer version of SMAPI` | info |
| R09 | Mod 有更新 | INFO | `update available` | info |

## 结果解读与限制

- 按 `[HH:mm:ss 级别 来源] 消息` 解析，支持 TRACE、DEBUG、INFO、WARN、ERROR 和 ALERT。来源可以有空格和括号。空行和格式不符的行保留原文与位置，不计入级别统计。
- 同一行按表格顺序采用首个匹配项。同类命中合并展示，保留各行证据。游戏来源的 R06 使用中性标题，不直接认定是 Mod 故障。
- 未匹配的 ERROR 按来源和消息合并，标明原因未识别。SMAPI 的 `Changed save serializer` 提示按块展示，保留列出的 Mod。两者都属于原文提示，不计为额外规则。因此“暂未识别出已知问题”可能和原文提示同时出现。
- 仅凭固定英文片段无法覆盖所有故障。翻译、措辞变化或节选可能影响结果。没有命中不代表游戏一定正常。更新信息仅来自日志。工具不联网查版本，也不自动修复。

## 固定回归样本

[SMAPI-log-sample.txt](SMAPI-log-sample.txt) 是一份 4144 行日志的 **25 行脱敏节选**。已移除本地路径、系统信息、启动日期、无关的 Mod 清单和资源记录。将原文完整粘贴到页面，预期得到以下结果。

- 版本为 `SMAPI 4.5.2 / 游戏 1.6.15`。共解析 22 行，另有 3 个空行。ERROR 1、WARN 5、INFO 1、TRACE 12、DEBUG 3、ALERT 0。
- 九条规则均未命中。报告共两张卡片。第 25 行的 `Galaxy auth failure` 来自 game，原因未识别。第 8–13 行的 5 条 WARN 和 1 个空行合并为 SpaceCore 存档兼容性提示。
- Harmony 补丁跟踪和 `Number of missing mods: 0` 均不生成卡片。该节选不能验证九条规则的正向命中。

## 可选的 GitHub Pages 部署

离线使用无需部署。只有在获得发布授权后才执行以下步骤。发布目录中的样本也可能公开可见，如只需发布工具，可以只发布 `index.html`。

1. 将 `index.html` 放在目标仓库发布分支的根目录，提交并推送。
2. 打开仓库的 **Settings → Pages**，在 **Build and deployment** 下将 **Source** 设为 **Deploy from a branch**。
3. 选择该分支（例如 `main`）和 **/(root)**，点击 **Save**。
4. 等待部署完成，打开 Pages 显示的网址检查页面。无需项目构建命令或依赖。详见 [GitHub Pages 发布源文档](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 许可

[MIT License](LICENSE) © 2026 Stardew Mod Doctor Contributors

