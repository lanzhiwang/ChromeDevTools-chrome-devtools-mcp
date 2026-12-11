# Chrome DevTools for agents

Chrome DevTools for agents (`chrome-devtools-mcp`) lets your coding agent (such as Antigravity, Claude, Cursor or Copilot) control and inspect a live Chrome browser. It is available as a Model-Context-Protocol (MCP) server and as a [CLI](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/cli.md). Both give your AI coding assistant access to the full power of Chrome DevTools for reliable automation, in-depth debugging, and performance analysis.
适用于智能体的 Chrome DevTools (`chrome-devtools-mcp`) 允许您的编码智能体(例如 Antigravity、Claude、Cursor 或 Copilot)控制和检查实时 Chrome 浏览器. 它既可以作为模型上下文协议 (MCP) 服务器使用, 也可以作为命令行界面 ([CLI]()) 使用. 这两种方式都使您的 AI 编码助手能够访问 Chrome DevTools 的全部功能, 从而实现可靠的自动化、深度调试和性能分析.

## Key features
主要特点

- Get performance insights: Uses [Chrome DevTools](https://github.com/ChromeDevTools/devtools-frontend) to record traces and extract actionable performance insights.
  获取性能洞察: 使用 [Chrome DevTools]() 记录跟踪并提取可操作的性能洞察.

- Advanced browser debugging: Analyze network requests, take screenshots and check browser console messages (with source-mapped stack traces).
  高级浏览器调试: 分析网络请求、截屏并检查浏览器控制台消息(带有源映射堆栈跟踪).

- Reliable automation. Uses [puppeteer](https://github.com/puppeteer/puppeteer) to automate actions in Chrome and automatically wait for action results.
  可靠的自动化. 使用 [Puppeteer]() 来自动执行 Chrome 中的操作并自动等待操作结果.

## Disclaimers
免责声明

`chrome-devtools-mcp` exposes content of the browser instance to the MCP clients allowing them to inspect, debug, and modify any data in the browser or DevTools. Avoid sharing sensitive or personal information that you don't want to share with MCP clients.
`chrome-devtools-mcp` 会将浏览器实例的内容暴露给 MCP 客户端, 允许他们检查、调试和修改浏览器或开发者工具中的任何数据. 请避免与 MCP 客户端共享您不想共享的敏感或个人信息.

`chrome-devtools-mcp` officially supports Google Chrome and [Chrome for Testing](https://developer.chrome.com/blog/chrome-for-testing/) only. Other Chromium-based browsers may work, but this is not guaranteed, and you may encounter unexpected behavior. Use at your own discretion. We are committed to providing fixes and support for the latest version of [Extended Stable Chrome](https://chromiumdash.appspot.com/schedule).
`chrome-devtools-mcp` 官方仅支持 Google Chrome 和 [Chrome for Testing](). 其他基于 Chromium 的浏览器可能也能运行, 但我们无法保证, 并且您可能会遇到一些意外情况. 请自行斟酌使用. 我们致力于为最新版 [Extended Stable Chrome]() 提供修复和支持.

Performance tools may send trace URLs to the Google CrUX API to fetch real-user experience data. This helps provide a holistic performance picture by presenting field data alongside lab data. This data is collected by the [Chrome User Experience Report (CrUX)](https://developer.chrome.com/docs/crux). To disable this, run with the `--no-performance-crux` flag.
性能工具可能会向 Google CrUX API 发送跟踪 URL 以获取真实用户体验数据. 这有助于将现场数据与实验室数据一同呈现, 从而提供更全面的性能概览. 这些数据由 [Chrome 用户体验报告 (CrUX)]() 收集. 要禁用此功能, 请使用 `--no-performance-crux` 标志运行命令.

## Usage statistics
使用情况统计

Google collects usage statistics (such as tool invocation success rates, latency, and environment information) to improve the reliability and performance of Chrome DevTools MCP.
Google 收集使用统计信息(例如工具调用成功率、延迟和环境信息), 以提高 Chrome DevTools MCP 的可靠性和性能.

Data collection is enabled by default. You can opt-out by passing the `--no-usage-statistics` flag when starting the server:
数据收集默认启用. 您可以通过在启动服务器时传递 `--no-usage-statistics` 标志来选择退出:

```json
"args": ["-y", "chrome-devtools-mcp@latest", "--no-usage-statistics"]
```

Google handles this data in accordance with the [Google Privacy Policy](https://policies.google.com/privacy).
Google 会根据 [Google 隐私权政策]()处理这些数据.

Google's collection of usage statistics for Chrome DevTools MCP is independent from the Chrome browser's usage statistics. Opting out of Chrome metrics does not automatically opt you out of this tool, and vice-versa.
Google 收集的 Chrome DevTools MCP 使用情况统计数据独立于 Chrome 浏览器的使用情况统计数据. 选择退出 Chrome 指标收集并不会自动退出此工具, 反之亦然.

Collection is disabled if `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` or `CI` env variables are set.
如果设置了 `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` 或 `CI` 环境变量, 则禁用数据收集.

## Update checks
更新检查

By default, the server periodically checks the npm registry for updates and logs a notification when a newer version is available. You can disable these update checks by setting the `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS` environment variable.
默认情况下, 服务器会定期检查 npm 注册表中的更新, 并在有新版本可用时记录通知. 您可以通过设置 `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS` 环境变量来禁用这些更新检查.

## Requirements

- [Node.js](https://nodejs.org/) [LTS](https://github.com/nodejs/Release#release-schedule) version.

- [Chrome](https://www.google.com/chrome/) current stable version or newer.

- [npm](https://www.npmjs.com/)

## Getting started

Add the following config to your MCP client:
将以下配置添加到您的 MCP 客户端:

```json
{
    "mcpServers": {
        "chrome-devtools": {
            "command": "npx",
            "args": [
                "-y",
                "chrome-devtools-mcp@latest"
            ]
        }
    }
}
```

> Note
> Using `chrome-devtools-mcp@latest` ensures that your MCP client will always use the latest version of the Chrome DevTools MCP server.
> 使用 `chrome-devtools-mcp@latest` 可确保您的 MCP 客户端始终使用最新版本的 Chrome DevTools MCP 服务器.
>

### MCP Client configuration

For setup instructions specific to your editor or agent (e.g. Antigravity, Claude Code, Cursor, VS Code), please see our [Client Configurations Guide](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/client-configurations.md).
有关您的编辑器或代理(例如 Antigravity、Claude Code、Cursor、VS Code)的具体设置说明, 请参阅我们的[客户端配置指南]().

### Your first prompt

Enter the following prompt in your MCP Client to check if everything is working:
在 MCP 客户端中输入以下提示, 以检查一切是否正常:

```
Check the performance of https://developers.chrome.com
```

Your MCP client should open the browser and record a performance trace.
您的 MCP 客户端应该打开浏览器并记录性能跟踪信息.

> Note
> The MCP server will start the browser automatically once the MCP client uses a tool that requires a running browser instance. Connecting to the Chrome DevTools MCP server on its own will not automatically start the browser.
> 当 MCP 客户端使用需要运行浏览器实例的工具时, MCP 服务器会自动启动浏览器. 单独连接到 Chrome DevTools MCP 服务器不会自动启动浏览器.
>

## CLI

The package also includes the `chrome-devtools` CLI. Use it to control the browser from your terminal without MCP:
该软件包还包含 `chrome-devtools` 命令行工具. 您可以使用它从终端控制浏览器, 而无需使用 MCP:

```shell
npm i chrome-devtools-mcp@latest -g
chrome-devtools navigate_page 1 --url "https://developers.chrome.com"
chrome-devtools take_screenshot 1 --filePath screenshot.png
chrome-devtools stop
```

See the [CLI guide](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/cli.md) for all commands and options.
请参阅 [CLI 指南]()以获取所有命令和选项.

## Skills

The package includes [skills](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills) that teach your agent how to use Chrome DevTools:
该软件包包含教授您的代理人如何使用 Chrome DevTools 的[技能]():

| Skill | Use it to |
| --- | --- |
| [chrome-devtools](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills/chrome-devtools) | Debug and automate pages with the MCP tools. <br> 使用 MCP 工具调试和自动化页面. |
| [chrome-devtools-cli](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills/chrome-devtools-cli) | Run the CLI and write shell scripts with it. <br> 运行命令行界面 (CLI) 并用它编写 shell 脚本. |
| [a11y-debugging](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills/a11y-debugging) | Audit and fix accessibility issues. <br> 审核并修复无障碍访问问题. |
| [cookie-debugging](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills/cookie-debugging) | Debug cookies, sessions, and authentication. <br> 调试 cookie、会话和身份验证. |
| [debug-optimize-lcp](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills/debug-optimize-lcp) | Debug and improve Largest Contentful Paint. <br> 调试并改进最大内容绘制. |
| [inspect-in-devtools](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills/inspect-in-devtools) | Inspect targets and address comments in DevTools. <br> 在开发者工具中检查目标并解决注释. |
| [memory-leak-debugging](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills/memory-leak-debugging) | Find and fix memory leaks. <br> 查找并修复内存泄漏. |
| [troubleshooting](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/skills/troubleshooting) | Fix connection problems between MCP and Chrome. <br> 修复 MCP 和 Chrome 之间的连接问题. |

### Install skills as a plugin

A plugin installs the MCP server and all skills, including the CLI skill:
插件会安装 MCP 服务器和所有技能, 包括 CLI 技能:

- Claude Code: Run `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp`, then `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`.

- Codex: Run `codex plugin marketplace add ChromeDevTools/chrome-devtools-mcp`, then `codex plugin add chrome-devtools-mcp@chrome-devtools-plugins`.

- Copilot / VS Code: Run Chat: Install Plugin From Source and enter `ChromeDevTools/chrome-devtools-mcp`.

- Gemini CLI: Run `gemini extensions install --auto-update https://github.com/ChromeDevTools/chrome-devtools-mcp`.

See the [Client Configurations Guide](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/client-configurations.md) for more information.
更多信息请参阅[客户端配置指南]().

### Install skills manually

If your agent does not support plugins, copy the skill folders into the skills directory of your agent. The npm package contains the skills:
如果您的代理不支持插件, 请将技能文件夹复制到代理的 skills 目录中. npm 包包含以下技能:

```shell
npm i chrome-devtools-mcp@latest -g
# Example for Claude Code. Use the skills directory of your agent.
mkdir -p ~/.claude/skills
cp -R "$(npm root -g)/chrome-devtools-mcp/skills/chrome-devtools-cli" ~/.claude/skills/
```

> Important
> The `chrome-devtools-cli` skill requires the CLI. Install the package globally before you use the skill.
> `chrome-devtools-cli` 技能需要 CLI. 请在使用该技能之前全局安装该软件包.
>

### Keep skills up to date
保持技能与时俱进

Skills describe the tools of a specific version. Update the skills each time you update the MCP server or the CLI. Outdated skills can tell your agent to use tools or parameters that changed.
技能描述了特定版本的工具. 每次更新 MCP 服务器或 CLI 时, 都需要更新技能. 过时的技能可能会导致代理使用已更改的工具或参数.

- Plugins: Use the update command of the plugin manager of your agent. The Gemini CLI command above enables automatic updates with `--auto-update`.

- Manual installs: Update the package, then copy the skill folders again:

```shell
npm i chrome-devtools-mcp@latest -g
mkdir -p ~/.claude/skills
cp -R "$(npm root -g)/chrome-devtools-mcp/skills/chrome-devtools-cli" ~/.claude/skills/
```

## Tools

If you run into any issues, checkout our [troubleshooting guide](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/troubleshooting.md). See the full [Tool Reference](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/tool-reference.md) for a complete list of all supported MCP capabilities.
如果遇到任何问题, 请查看我们的[故障排除指南](). 有关所有受支持的 MCP 功能的完整列表, 请参阅完整的[工具参考]().

## Configuration

Find the complete list of server parameters (e.g., `--headless`, `--isolated`, `--slim`) and how to configure WebSocket connections in the [Configuration Guide](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/configuration.md).
请参阅[配置指南](), 了解服务器参数(例如 `--headless`、`--isolated`、`--slim` )的完整列表以及如何配置 WebSocket 连接.

For basic browser tasks only, the `--slim` flag exposes a reduced set of tools. See the [Slim tool reference](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/slim-tool-reference.md).
仅用于基本浏览器任务时, `--slim` 标志会启用一组精简的工具. 请参阅 [Slim 工具参考文档]().

## Advanced Usage

For advanced features such as handling concurrent sessions, persistent user data directories, using a custom or non-standard browser path (`--executablePath`), enabling Chrome Built-in AI APIs in automated sessions, connecting to a running Chrome instance instead of starting a new one, or debugging on Android, see our [Advanced Usage Guide](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/chrome-devtools-mcp-v1.16.0/docs/advanced-usage.md).
对于处理并发会话、持久用户数据目录、使用自定义或非标准浏览器路径(`--executablePath`)、在自动化会话中启用 Chrome 内置 AI API、连接到正在运行的 Chrome 实例而不是启动新实例或在 Android 上进行调试等高级功能, 请参阅我们的[高级使用指南]().

## Integrating as a browser subagent
集成为浏览器子代理

If you are developing agentic tooling and want to provide an integrated browser subagent as part of your product, we recommend building on top of Chrome DevTools for agents.
如果您正在开发代理工具, 并且希望将集成的浏览器子代理作为产品的一部分, 我们建议您基于 Chrome DevTools for agents 进行构建.

For a reference implementation, see the [Gemini CLI browser agent documentation](https://geminicli.com/docs/core/subagents/#browser-agent).
有关参考实现, 请参阅 [Gemini CLI 浏览器代理文档]().
