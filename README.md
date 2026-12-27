# claude-statusline

[中文](README.zh-CN.md)

A status line for Claude Code that keeps the model, context, cache countdown, and 5-hour and weekly limits visible below the prompt box, so you don't have to keep typing `/usage`.

![Status line preview: the first line shows the model, folder, git branch, context, cache countdown and lines changed; the second line shows two-layer progress bars for the 5-hour and weekly limits](assets/preview.png)

The labels in the status line and the installer's messages are in Chinese. The [table below](#what-it-shows) explains each label.

## Install

```sh
git clone https://github.com/justinchoi929/claude-statusline.git
cd claude-statusline
./install.sh
```

Then start a new Claude Code session.

The installer copies `statusline.sh` to `~/.claude/` and changes only the `statusLine` entry in `settings.json`. Any file it changes is first backed up as `.bak-<timestamp>`. If `CLAUDE_CONFIG_DIR` is set, it installs there instead.

Requirements:

- `git` and `jq` (1.6 or later)
- A [Nerd Font](https://www.nerdfonts.com/); without one, the icons show up as boxes
- A terminal with true color support, such as Ghostty or iTerm2. The Terminal app in older versions of macOS may not show the colors correctly

## What it shows

| Item | Description |
| --- | --- |
| Model · effort | A lightning icon is added when fast mode is on |
| Folder | Name of the current folder |
| Git branch | `●` uncommitted changes (new files not included), `↑2` 2 commits to push, `↓2` 2 commits to pull |
| Context | Percentage used and token count. Turns yellow at 70% and red at 90% |
| `缓存 59 分` | Prompt cache: minutes until it expires (59 here). `缓存已失效` means it has expired: your next message reprocesses the whole context, which uses more of your limits |
| `+156 -23` | Lines added and removed in this session |
| `5h`, `周` | 5-hour and weekly limits, followed by the reset time. `周一` to `周六` are Monday to Saturday, `周日` is Sunday, and `已重置` means the limit has reset |

Each limit bar has two layers: **the top is how much of the limit you have used, and the bottom is how much of the 5-hour or weekly window has passed**. If the top is longer than the bottom, you are using the limit faster than time is passing. The bar turns yellow at 70% used, or when usage is more than 10 percentage points ahead of time, and red at 90%.

- Limits are only available with a subscription account, and appear after the first reply in a session.
- Items wrap onto another line when the window is too narrow.
- Items without data are hidden.

The script only reads the data Claude Code passes to it and your local git status. It makes no network requests and uses no tokens.

## Update and uninstall

```sh
# Update
git pull && ./install.sh
```

To uninstall, remove `statusLine` from `~/.claude/settings.json`, then delete `~/.claude/statusline.sh`.

## Customize

Edit `statusline.sh`, then run `./install.sh` again. The color table is at the top of the file, and the order of the items is at the bottom.

Tested on macOS with jq 1.6 and 1.8.1. Not tested on Linux.

## Credits

The style is inspired by [CCometixLine](https://github.com/Haleclipse/CCometixLine) (MIT), and the colors come from [Catppuccin](https://github.com/catppuccin/catppuccin) Mocha. This is a personal project and is not affiliated with Anthropic.

## License

[MIT](LICENSE)
