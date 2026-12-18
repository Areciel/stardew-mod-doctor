# Stardew Mod Doctor

English · [简体中文](README.zh-CN.md)

An offline SMAPI log assistant for Stardew Valley with a Simplified Chinese interface and reports. V1 includes the interface, styles, parser and nine fixed rules in [index.html](index.html). All you need is a modern browser. No installation or server is required.

## How to use

1. Double-click `index.html`.
2. Open your log in a text editor, select all, copy and paste into **SMAPI 日志**. Keep the first line and blank lines where possible.
3. Click **开始诊断** (Diagnose). The overview shows the SMAPI and game versions from the first line, counts by level and the number of parsed lines. Missing version information displays as **未识别** (unrecognized).
4. Review the severity, source, explanation, steps and original numbered lines in each card. Line numbers start at 1 in the pasted text.
5. Click **清空** (Clear) to reset the page. Editing the input also clears the previous report. Run the diagnosis again after edits.

## Finding your log

Start the game with SMAPI and reproduce the issue. Open the appropriate location from [SMAPI's log instructions](https://smapi.io/log).

| System | Steps and path |
| --- | --- |
| Windows (Steam or GOG) | Press Win + R, enter `%appdata%\StardewValley\ErrorLogs` and press Enter |
| Windows (Xbox app) | Press Win + R and enter `%localappdata%\Packages\ConcernedApe.StardewValleyPC_0c8vynj4cqe4e\LocalCache\Roaming\StardewValley\ErrorLogs`. Try the preceding path if unavailable |
| macOS | Use Go to Folder in Finder and enter `~/.config/StardewValley/ErrorLogs` |
| Linux | Enter `~/.config/StardewValley/ErrorLogs` in your file manager's location bar |

Use `SMAPI-crash.txt` if present, otherwise open `SMAPI-latest.txt`. Copy the contents. No upload is needed.

## Privacy

Parsing and matching run in your browser. The page does not upload logs, store history, contact external services or read or modify game files. Review usernames, local paths and other personal details before sharing evidence with a community.

## Nine rules

Every rule has `verification` set to `verified`. Both the level and message conditions must match. Matching is case-insensitive. R05 requires both fragments in the same message.

| ID | Name | Allowed levels | Message contains | Severity |
| --- | --- | --- | --- | --- |
| R01 | Missing manifest.json | ERROR / WARN | `doesn't have a manifest.json` | error |
| R02 | Missing dependencies | ERROR / WARN | `requires mods which aren't installed` | error |
| R03 | Older SMAPI version | ERROR / WARN | `older version of SMAPI` | error |
| R04 | Duplicate Mod ID | ERROR / WARN | `already loaded from` | error |
| R05 | Missing or unloadable DLL | ERROR / WARN | `couldn't be loaded` and `.dll` | error |
| R06 | Mod failed to load | ERROR | `failed to load` | error |
| R07 | Missing or modified game files | ERROR / WARN | `missing or modified content files` | error |
| R08 | SMAPI update | INFO | `newer version of SMAPI` | info |
| R09 | Mod update | INFO | `update available` | info |

## Reading the results and limitations

- Lines follow `[HH:mm:ss level source] message`. Supported levels are TRACE, DEBUG, INFO, WARN, ERROR and ALERT. Sources may include spaces and parentheses. Blank and unparsed lines retain their text and position and are excluded from level counts.
- The first matching rule in table order wins for each line. Matches are grouped by rule with all evidence retained. Game-sourced R06 matches have a separate neutral heading to avoid attributing a game error to a mod.
- Unmatched ERROR lines are grouped by source and message with the cause marked unknown. The SMAPI `Changed save serializer` block is shown together with the listed mods. Both are log notices outside the nine rules. The no-known-issues message can therefore appear alongside these notices.
- Fixed English phrases cannot cover every failure. Translation, wording changes and excerpts can affect results. Zero matches cannot establish that the game is healthy. Update notices come only from the log. There are no online version checks or automatic repairs.

## Fixed regression sample

[SMAPI-log-sample.txt](SMAPI-log-sample.txt) is a **25-line redacted excerpt** from a 4,144-line log. Local paths, system details, the launch date and unrelated mod listings and asset records have been removed. Paste the entire excerpt unchanged to check these expected results.

- Version display of `SMAPI 4.5.2 / 游戏 1.6.15`. There are 22 parsed lines and 3 blank lines. Counts are ERROR 1, WARN 5, INFO 1, TRACE 12, DEBUG 3 and ALERT 0.
- None of the nine rules match. Two cards are shown. The `Galaxy auth failure` on line 25 comes from game and its cause is unknown. The five WARN entries and one blank line on lines 8–13 form one SpaceCore save compatibility notice.
- Harmony patch traces and `Number of missing mods: 0` produce no cards. This excerpt cannot verify positive hits for the nine rules.

## Optional GitHub Pages deployment

Offline use requires no deployment. Only publish with authorization. The sample in the published directory may also become public. To publish just the tool, include only `index.html`.

1. Place `index.html` at the root of the publishing branch in the target repository. Commit and push.
2. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select the branch (for example, `main`) and **/(root)**, then click **Save**.
4. Wait for deployment and open the URL shown by Pages. No project build command or dependencies are required. See the [GitHub Pages publishing source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## License

[MIT License](LICENSE) © 2026 Stardew Mod Doctor Contributors

