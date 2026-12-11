# Chrome DevTools for agents

Chrome DevTools for agents (`chrome-devtools-mcp`) lets your coding agent (such as Antigravity, Claude, Cursor or Copilot) control and inspect a live Chrome browser. It acts as a Model-Context-Protocol (MCP) server, giving your AI coding assistant access to the full power of Chrome DevTools for reliable automation, in-depth debugging, and performance analysis. A [CLI](https://github.com/lanzhiwang/ChromeDevTools-chrome-devtools-mcp/blob/learn-chrome-devtools-mcp-v1.1.1/docs/cli.md) is also provided for use without MCP.
Chrome DevTools for agents ( `chrome-devtools-mcp` ) 允许您的编码代理(例如 Antigravity、Claude、Cursor 或 Copilot)控制和检查实时 Chrome 浏览器. 它充当模型上下文协议 (MCP) 服务器, 使您的 AI 编码助手能够访问 Chrome DevTools 的全部功能, 从而实现可靠的自动化、深度调试和性能分析. 此外, 它还提供了一个命令行界面 [CLI](), 无需 MCP 即可使用.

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
要求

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

If you are interested in doing only basic browser tasks, use the `--slim` mode:
如果您只想执行基本的浏览器任务, 请使用 `--slim` 模式:

```json
{
    "mcpServers": {
        "chrome-devtools": {
            "command": "npx",
            "args": [
                "-y",
                "chrome-devtools-mcp@latest",
                "--slim",
                "--headless"
            ]
        }
    }
}
```

See [Slim tool reference](https://github.com/lanzhiwang/ChromeDevTools-chrome-devtools-mcp/blob/learn-chrome-devtools-mcp-v1.1.1/docs/slim-tool-reference.md).
请参阅 [Slim 工具参考文档]().

### MCP Client configuration
MCP 客户端配置

* Claude Code

Install via CLI (MCP only)

Use the Claude Code CLI to add the Chrome DevTools MCP server ([guide](https://code.claude.com/docs/en/mcp)):
使用 Claude Code CLI 添加 Chrome DevTools MCP 服务器(指南):

```shell
claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest
```

Install as a Plugin (MCP + Skills)

> [!NOTE] If you already had Chrome DevTools MCP installed previously for Claude Code, make sure to remove it first from your installation and configuration files.
> [!笔记] 如果您之前已为 Claude Code 安装了 Chrome DevTools MCP, 请务必先将其从安装和配置文件中删除.
>

To install Chrome DevTools MCP with skills, add the marketplace registry in Claude Code:
要安装带有技能的 Chrome DevTools MCP, 请在 Claude Code 中添加市场注册表:

```shell
/plugin marketplace add ChromeDevTools/chrome-devtools-mcp
```

Then, install the plugin:
然后, 安装插件:

```shell
/plugin install chrome-devtools-mcp@chrome-devtools-plugins
```

Restart Claude Code to have the MCP server and skills load (check with `/skills`).
重启 Claude Code 以加载 MCP 服务器和技能(使用 `/skills` 检查).

> [!TIP] If the plugin installation fails with a `Failed to clone repository` error (e.g., HTTPS connectivity issues behind a corporate firewall), see the [troubleshooting guide](https://github.com/lanzhiwang/ChromeDevTools-chrome-devtools-mcp/blob/learn-chrome-devtools-mcp-v1.1.1/docs/troubleshooting.md#claude-code-plugin-installation-fails-with-failed-to-clone-repository) for workarounds, or use the CLI installation method above instead.
> [!TIP] 如果插件安装失败并出现 `Failed to clone repository` 错误(例如, 企业防火墙后的 HTTPS 连接问题), 请参阅故障排除指南以了解解决方法, 或者改用上面的 CLI 安装方法.
>

* Codex

Follow the [configure MCP guide](https://developers.openai.com/codex/mcp/#configure-with-the-cli) using the standard config from above. You can also install the Chrome DevTools MCP server using the Codex CLI:
请按照上述标准配置, 按照 MCP 配置指南进行操作. 您也可以使用 Codex CLI 安装 Chrome DevTools MCP 服务器:

```shell
codex mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
```

On Windows 11

Configure the Chrome install location and increase the startup timeout by updating `.codex/config.toml` and adding the following `env` and `startup_timeout_ms` parameters:
配置 Chrome 安装位置并增加启动超时时间, 方法是更新 `.codex/config.toml` 并添加以下 `env` 和 `startup_timeout_ms` 参数:

```toml
[mcp_servers.chrome-devtools]
command = "cmd"
args = [
    "/c",
    "npx",
    "-y",
    "chrome-devtools-mcp@latest",
]
env = { SystemRoot="C:\\Windows", PROGRAMFILES="C:\\Program Files" }
startup_timeout_ms = 20_000
```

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

## Tools

If you run into any issues, checkout our [troubleshooting guide](https://github.com/lanzhiwang/ChromeDevTools-chrome-devtools-mcp/blob/learn-chrome-devtools-mcp-v1.1.1/docs/troubleshooting.md).
如果遇到任何问题, 请查看我们的[故障排除指南]().

- Input automation (10 tools)
  输入自动化 (10 种工具)

  - [click]()
  - [drag]()
  - [fill]()
  - [fill_form]()
  - [handle_dialog]()
  - [hover]()
  - [press_key]()
  - [type_text]()
  - [upload_file]()
  - [click_at]()

- Navigation automation (6 tools)
  导航自动化 (6 种工具)

  - [close_page]()
  - [list_pages]()
  - [navigate_page]()
  - [new_page]()
  - [select_page]()
  - [wait_for]()

- Emulation (2 tools)
  仿真 (2 个工具)

  - [emulate]()
  - [resize_page]()

- Performance (3 tools)
  性能 (3 种工具)

  - [performance_analyze_insight]()
  - [performance_start_trace]()
  - [performance_stop_trace]()

- Network (2 tools)
  网络 (2 个工具)

  - [get_network_request]()
  - [list_network_requests]()

- Debugging (8 tools)
  调试 (8 种工具)

  - [evaluate_script]()
  - [get_console_message]()
  - [lighthouse_audit]()
  - [list_console_messages]()
  - [take_screenshot]()
  - [take_snapshot]()
  - [screencast_start]()
  - [screencast_stop]()

- Memory (5 tools)
  内存 (5 种工具)

  - [take_heapsnapshot]()
  - [get_heapsnapshot_class_nodes]()
  - [get_heapsnapshot_details]()
  - [get_heapsnapshot_retainers]()
  - [get_heapsnapshot_summary]()

- Extensions (5 tools)
  扩展程序 (5 个工具)

  - [install_extension]()
  - [list_extensions]()
  - [reload_extension]()
  - [trigger_extension_action]()
  - [uninstall_extension]()

- Third-party (2 tools)
  第三方 (2 个工具)

  - [execute_3p_developer_tool]()
  - [list_3p_developer_tools]()

- WebMCP (2 tools)
  WebMCP (2 个工具)

  - [execute_webmcp_tool]()
  - [list_webmcp_tools]()

## Configuration

The Chrome DevTools MCP server supports the following configuration option:
Chrome DevTools MCP 服务器支持以下配置选项:

- `--autoConnect`/`--auto-connect` If specified, automatically connects to a browser (Chrome 144+) running locally from the user data directory identified by the channel param (default channel is stable). Requires the remote debugging server to be started in the Chrome instance via chrome://inspect/#remote-debugging.
  `--autoConnect`/`--auto-connect` 如果指定, 则自动连接到从通道参数指定的用户数据目录(默认通道为 stable)本地运行的浏览器(Chrome 144+). 需要通过 chrome://inspect/#remote-debugging 在 Chrome 实例中启动远程调试服务器.

  - Type: boolean
  - Default: `false`

- `--browserUrl`/`--browser-url`, `-u` Connect to a running, debuggable Chrome instance (e.g. `http://127.0.0.1:9222`). For more details see: https://github.com/ChromeDevTools/chrome-devtools-mcp#connecting-to-a-running-chrome-instance.
  `--browserUrl`/`--browser-url`, `-u` 连接到正在运行且可调试的 Chrome 实例(例如 `http://127.0.0.1:9222` ). 更多详情请参见: https://github.com/ChromeDevTools/chrome-devtools-mcp#connecting-to-a-running-chrome-instance

  - Type: string

- `--wsEndpoint`/`--ws-endpoint`, `-w` WebSocket endpoint to connect to a running Chrome instance (e.g., ws://127.0.0.1:9222/devtools/browser/). Alternative to --browserUrl.
  `--wsEndpoint`/`--ws-endpoint`, `-w` 用于连接到正在运行的 Chrome 实例的 WebSocket 端点(例如, ws://127.0.0.1:9222/devtools/browser/). 可替代 --browserUrl.

  - Type: string

- `--wsHeaders`/`--ws-headers` Custom headers for WebSocket connection in JSON format (e.g., '{"Authorization":"Bearer token"}'). Only works with --wsEndpoint.
  `--wsHeaders`/`--ws-headers` 自定义 WebSocket 连接请求头, 格式为 JSON(例如, '{"Authorization":"Bearer token"}'). 仅当使用 --wsEndpoint 参数时才有效.

  - Type: string

- `--headless` Whether to run in headless (no UI) mode.
  `--headless` 是否以无头(无用户界面)模式运行.

  - Type: boolean
  - Default: `false`

- `--executablePath`/`--executable-path`, `-e` Path to custom Chrome executable.
  `--executablePath`/`--executable-path`, `-e` 自定义 Chrome 可执行文件的路径.

  - Type: string

- `--isolated` If specified, creates a temporary user-data-dir that is automatically cleaned up after the browser is closed. Defaults to false.
  `--isolated` 如果指定, 则会创建一个临时用户数据目录, 该目录会在浏览器关闭后自动清理. 默认为 false.

  - Type: boolean

- `--userDataDir`/`--user-data-dir` Path to the user data directory for Chrome. Default is $HOME/.cache/chrome-devtools-mcp/chrome-profile$CHANNEL_SUFFIX_IF_NON_STABLE
  `--userDataDir`/`--user-data-dir` Chrome 用户数据目录的路径. 默认值为 $HOME/.cache/chrome-devtools-mcp/chrome-profile$CHANNEL_SUFFIX_IF_NON_STABLE

  - Type: string

- `--channel` Specify a different Chrome channel that should be used. The default is the stable channel version.
  `--channel` 指定要使用的其他 Chrome 版本. 默认值为稳定版.

  - Type: string
  - Choices: `canary`, `dev`, `beta`, `stable`

- `--logFile`/`--log-file` Path to a file to write debug logs to. Set the env variable `DEBUG` to `*` to enable verbose logs. Useful for submitting bug reports.
  `--logFile`/`--log-file` 用于写入调试日志的文件路径. 将环境变量 `DEBUG` 设置为 `*` 可启用详细日志. 这对于提交错误报告非常有用.

  - Type: string

- `--viewport` Initial viewport size for the Chrome instances started by the server. For example, `1280x720`. In headless mode, max size is 3840x2160px.
  `--viewport` 服务器启动的 Chrome 实例的初始视口大小. 例如, `1280x720`. 在无头模式下, 最大尺寸为 3840x2160 像素.

  - Type: string

- `--proxyServer`/`--proxy-server` Proxy server configuration for Chrome passed as --proxy-server when launching the browser. See https://www.chromium.org/developers/design-documents/network-settings/ for details.
  `--proxyServer`/`--proxy-server` Chrome 的代理服务器配置在启动浏览器时以 `--proxy-server` 参数传递. 详情请参阅 https://www.chromium.org/developers/design-documents/network-settings/

  - Type: string

- `--acceptInsecureCerts`/`--accept-insecure-certs` If enabled, ignores errors relative to self-signed and expired certificates. Use with caution.
  `--acceptInsecureCerts`/`--accept-insecure-certs` 启用后, 将忽略与自签名证书和过期证书相关的错误. 请谨慎使用.

  - Type: boolean

- `--experimentalPageIdRouting`/`--experimental-page-id-routing` Whether to expose pageId on page-scoped tools and route requests by page ID (useful for concurrent agent sessions).
  `--experimentalPageIdRouting`/`--experimental-page-id-routing` 是否在页面范围的工具中公开 pageId, 并按页面 ID 路由请求(对并发代理会话很有用).

  - Type: boolean

- `--experimentalDevtools`/`--experimental-devtools` Whether to enable automation over DevTools targets
  `--experimentalDevtools`/`--experimental-devtools` 是否启用 DevTools 目标的自动化

  - Type: boolean

- `--experimentalVision`/`--experimental-vision` Whether to enable coordinate-based tools such as click_at(x,y). Usually requires a computer-use model able to produce accurate coordinates by looking at screenshots.
  `--experimentalVision`/`--experimental-vision` 是否启用基于坐标的工具, 例如 click_at(x,y). 通常需要计算机能够通过查看屏幕截图生成精确坐标.

  - Type: boolean

- `--experimentalMemory`/`--experimental-memory` Whether to enable experimental memory tools.
  `--experimentalMemory`/`--experimental-memory` 是否启用实验性内存工具.

  - Type: boolean

- `--experimentalStructuredContent`/`--experimental-structured-content` Whether to output structured formatted content.
  `--experimentalStructuredContent`/`--experimental-structured-content` 是否输出结构化格式化内容.

  - Type: boolean

- `--experimentalIncludeAllPages`/`--experimental-include-all-pages` Whether to include all kinds of pages such as webviews or background pages as pages.
  `--experimentalIncludeAllPages`/`--experimental-include-all-pages` 是否将各种类型的页面(例如网页视图或背景页面)都视为页面.

  - Type: boolean

- `--experimentalScreencast`/`--experimental-screencast` Exposes experimental screencast tools (requires ffmpeg). Install ffmpeg https://www.ffmpeg.org/download.html and ensure it is available in the MCP server PATH.
  `--experimentalScreencast`/`--experimental-screencast` 提供实验性的屏幕录制工具(需要 ffmpeg). 请从 https://www.ffmpeg.org/download.html 安装 ffmpeg, 并确保其位于 MCP 服务器的 PATH 环境变量中.

  - Type: boolean

- `--experimentalFfmpegPath`/`--experimental-ffmpeg-path` Path to ffmpeg executable for screencast recording.
  `--experimentalFfmpegPath`/`--experimental-ffmpeg-path` 用于屏幕录制的 ffmpeg 可执行文件的路径.

  - Type: string

- `--categoryExperimentalWebmcp`/`--category-experimental-webmcp` Set to true to enable debugging WebMCP tools. Requires Chrome 149+ with the following flags: `--enable-features=WebMCPTesting,DevToolsWebMCPSupport`
  `--categoryExperimentalWebmcp`/`--category-experimental-webmcp` 设置为 true 可启用 WebMCP 工具的调试功能. 需要 Chrome 149 或更高版本, 并启用以下标志: `--enable-features=WebMCPTesting,DevToolsWebMCPSupport`

  - Type: boolean

- `--chromeArg`/`--chrome-arg` Additional arguments for Chrome. Only applies when Chrome is launched by chrome-devtools-mcp.
  `--chromeArg`/`--chrome-arg` Chrome 的附加参数. 仅当 Chrome 由 chrome-devtools-mcp 启动时适用.

  - Type: array

- `--ignoreDefaultChromeArg`/`--ignore-default-chrome-arg` Explicitly disable default arguments for Chrome. Only applies when Chrome is launched by chrome-devtools-mcp.
  `--ignoreDefaultChromeArg`/`--ignore-default-chrome-arg` 显式禁用 Chrome 的默认参数. 仅当 Chrome 由 chrome-devtools-mcp 启动时生效.

  - Type: array

- `--categoryEmulation`/`--category-emulation` Set to false to exclude tools related to emulation.
  `--categoryEmulation`/`--category-emulation` 设置为 false 可排除与模拟相关的工具.

  - Type: boolean
  - Default: `true`

- `--categoryPerformance`/`--category-performance` Set to false to exclude tools related to performance.
  `--categoryPerformance`/`--category-performance` 设置为 false 可排除与性能相关的工具.

  - Type: boolean
  - Default: `true`

- `--categoryNetwork`/`--category-network` Set to false to exclude tools related to network.
  `--categoryNetwork`/`--category-network` 设置为 false 可排除与网络相关的工具.

  - Type: boolean
  - Default: `true`

- `--categoryExtensions`/`--category-extensions` Set to true to include tools related to extensions. Note: This feature is currently only supported with a pipe connection. autoConnect, browserUrl, and wsEndpoint are not supported with this feature until 149 will be released.
  `--categoryExtensions`/`--category-extensions` 设置为 true 可包含与扩展程序相关的工具. 注意: 此功能目前仅支持管道连接. 在 149 版本发布之前, 此功能不支持 autoConnect、browserUrl 和 wsEndpoint.

  - Type: boolean
  - Default: `false`

- `--categoryExperimentalThirdParty`/`--category-experimental-third-party` Set to true to enable third-party developer tools exposed by the inspected page itself
  `--categoryExperimentalThirdParty`/`--category-experimental-third-party` 设置为 true 可启用被检查页面本身公开的第三方开发者工具.

  - Type: boolean
  - Default: `false`

- `--performanceCrux`/`--performance-crux` Set to false to disable sending URLs from performance traces to CrUX API to get field performance data.
  `--performanceCrux`/`--performance-crux` 设置为 false 可禁用从性能跟踪向 CrUX API 发送 URL 以获取字段性能数据.

  - Type: boolean
  - Default: `true`

- `--usageStatistics`/`--usage-statistics` Set to false to opt-out of usage statistics collection. Google collects usage data to improve the tool, handled under the Google Privacy Policy (https://policies.google.com/privacy). This is independent from Chrome browser metrics. Disabled if `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` or `CI` env variables are set.
  `--usageStatistics`/`--usage-statistics` 设置为 false 可选择退出使用统计信息收集. Google 会收集使用数据以改进该工具, 并遵守 Google 隐私权政策 ( https://policies.google.com/privacy ). 这与 Chrome 浏览器指标无关. 如果设置了 `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` 或 `CI` 环境变量, 则此功能将被禁用.

  - Type: boolean
  - Default: `true`

- `--slim` Exposes a "slim" set of 3 tools covering navigation, script execution and screenshots only. Useful for basic browser tasks.
  `--slim` 仅提供一套包含 3 个工具的"精简版", 涵盖导航、脚本执行和屏幕截图. 适用于基本的浏览器操作.

  - Type: boolean

- `--redactNetworkHeaders`/`--redact-network-headers` If true, redacts some of the network headers considered sensitive before returning to the client.
  `--redactNetworkHeaders`/`--redact-network-headers` 如果属实, 则在返回给客户端之前, 删除一些被认为是敏感的网络标头.

  - Type: boolean
  - Default: `false`

Pass them via the `args` property in the JSON configuration. For example:
通过 JSON 配置中的 `args` 属性传递它们. 例如:

```json
{
    "mcpServers": {
        "chrome-devtools": {
            "command": "npx",
            "args": [
                "chrome-devtools-mcp@latest",
                "--channel=canary",
                "--headless=true",
                "--isolated=true"
            ]
        }
    }
}
```

### Connecting via WebSocket with custom headers
通过 WebSocket 连接并自定义标头

You can connect directly to a Chrome WebSocket endpoint and include custom headers (e.g., for authentication):
您可以直接连接到 Chrome WebSocket 端点并包含自定义标头(例如, 用于身份验证):

```json
{
    "mcpServers": {
        "chrome-devtools": {
            "command": "npx",
            "args": [
                "chrome-devtools-mcp@latest",
                "--wsEndpoint=ws://127.0.0.1:9222/devtools/browser/<id>",
                "--wsHeaders={\"Authorization\":\"Bearer YOUR_TOKEN\"}"
            ]
        }
    }
}
```

To get the WebSocket endpoint from a running Chrome instance, visit `http://127.0.0.1:9222/json/version` and look for the `webSocketDebuggerUrl` field.
要从正在运行的 Chrome 实例获取 WebSocket 端点, 请访问 `http://127.0.0.1:9222/json/version` 并查找 `webSocketDebuggerUrl` 字段.

You can also run `npx chrome-devtools-mcp@latest --help` to see all available configuration options.
您还可以运行 `npx chrome-devtools-mcp@latest --help` 查看所有可用的配置选项.

## Concepts

### Concurrent sessions
并发会话

Most MCP clients start one Chrome DevTools MCP server per conversation. If your client shares a single server instance across concurrent agents or subagents, start the server with `--experimentalPageIdRouting`. This exposes `pageId` on page-scoped tools so each agent can route tool calls to the tab it is working with.
大多数 MCP 客户端每次会话都会启动一个 Chrome DevTools MCP 服务器. 如果您的客户端在多个并发代理或子代理之间共享同一个服务器实例, 请使用 `--experimentalPageIdRouting` 参数启动服务器. 这样, 页面级工具的 `pageId` 将被公开, 以便每个代理可以将工具调用路由到它正在处理的标签页.

```json
{
    "mcpServers": {
        "chrome-devtools": {
            "command": "npx",
            "args": [
                "-y",
                "chrome-devtools-mcp@latest",
                "--experimentalPageIdRouting"
            ]
        }
    }
}
```

If you run multiple independent MCP client sessions and want each session to launch its own temporary Chrome profile, also pass `--isolated`. This avoids sharing the default Chrome DevTools MCP user data directory between those server instances.
如果您运行多个独立的 MCP 客户端会话, 并希望每个会话启动自己的临时 Chrome 配置文件, 请同时传递 `--isolated` 参数. 这样可以避免这些服务器实例之间共享默认的 Chrome DevTools MCP 用户数据目录.

### User data directory

`chrome-devtools-mcp` starts a Chrome's stable channel instance using the following user data directory:
`chrome-devtools-mcp` 使用以下用户数据目录启动 Chrome 的稳定版实例:

- Linux/macOS: `$HOME/.cache/chrome-devtools-mcp/chrome-profile-$CHANNEL`

- Windows: `%HOMEPATH%/.cache/chrome-devtools-mcp/chrome-profile-$CHANNEL`


The user data directory is not cleared between runs and shared across all instances of `chrome-devtools-mcp`. Set the `isolated` option to `true` to use a temporary user data dir instead which will be cleared automatically after the browser is closed.
用户数据目录在每次运行之间不会被清除, 并且在所有 `chrome-devtools-mcp` 实例之间共享. 请将 `isolated` 选项设置为 `true` 改为使用临时用户数据目录, 该目录将在完成后自动清除.

### Connecting to a running Chrome instance
正在连接到正在运行的 Chrome 实例

By default, the Chrome DevTools MCP server will start a new Chrome instance with a dedicated profile. This might not be ideal in all situations:
默认情况下, Chrome DevTools MCP 服务器会启动一个使用专用配置文件的新 Chrome 实例. 这在某些情况下可能并非理想之选:

- If you would like to maintain the same application state when alternating between manual site testing and agent-driven testing.
  如果您希望在手动站点测试和代理驱动测试之间交替时保持相同的应用程序状态.

- When the MCP needs to sign into a website. Some accounts may prevent sign-in when the browser is controlled via WebDriver (the default launch mechanism for the Chrome DevTools MCP server).
  当 MCP 需要登录网站时, 某些帐户可能会阻止通过 WebDriver(Chrome DevTools MCP 服务器的默认启动机制)控制的浏览器登录.

- If you're running your LLM inside a sandboxed environment, but you would like to connect to a Chrome instance that runs outside the sandbox.
  如果您在沙盒环境中运行 LLM, 但您想连接到在沙盒之外运行的 Chrome 实例.

In these cases, start Chrome first and let the Chrome DevTools MCP server connect to it. There are two ways to do so:
在这种情况下, 请先启动 Chrome 浏览器, 然后让 Chrome DevTools MCP 服务器连接到它. 有两种方法可以实现这一点:

- Automatic connection (available in Chrome 144): best for sharing state between manual and agent-driven testing.
  自动连接(Chrome 144 版本可用): 最适合在手动测试和代理驱动测试之间共享状态.

- Manual connection via remote debugging port: best when running inside a sandboxed environment.
  通过远程调试端口手动连接: 在沙盒环境中运行时效果最佳.

#### Automatically connecting to a running Chrome instance
自动连接到正在运行的 Chrome 实例

Step 1: Set up remote debugging in Chrome
步骤 1: 在 Chrome 浏览器中设置远程调试

In Chrome (>= M144), do the following to set up remote debugging:
在 Chrome 浏览器(版本 >= M144)中, 请执行以下操作以设置远程调试:

1. Navigate to `chrome://inspect/#remote-debugging` to enable remote debugging.
  导航至 `chrome://inspect/#remote-debugging` 以启用远程调试.

2. Follow the dialog UI to allow or disallow incoming debugging connections.
  按照对话框界面的指示, 允许或禁止传入的调试连接.

Step 2: Configure Chrome DevTools MCP server to automatically connect to a running Chrome Instance
步骤 2: 配置 Chrome DevTools MCP 服务器以自动连接到正在运行的 Chrome 实例

To connect the `chrome-devtools-mcp` server to the running Chrome instance, use `--autoConnect` command line argument for the MCP server.
要将 `chrome-devtools-mcp` 服务器连接到正在运行的 Chrome 实例, 请使用 MCP 服务器的 `--autoConnect` 命令行参数.

The following code snippet is an example configuration for gemini-cli:
以下代码片段是 gemini-cli 的一个配置示例:

```json
{
    "mcpServers": {
        "chrome-devtools": {
            "command": "npx",
            "args": [
                "chrome-devtools-mcp@latest",
                "--autoConnect"
            ]
        }
    }
}
```

Step 3: Test your setup
步骤 3: 测试您的设置

Make sure your browser is running. Open gemini-cli and run the following prompt:
请确保浏览器正在运行. 打开 gemini-cli 并运行以下提示符:

```
Check the performance of https://developers.chrome.com
```

> Note
> The `autoConnect` option requires the user to start Chrome. If the user has multiple active profiles, the MCP server will connect to the default profile (as determined by Chrome). The MCP server has access to all open windows for the selected profile.
> `autoConnect` 选项要求用户启动 Chrome 浏览器. 如果用户有多个活动配置文件, MCP 服务器将连接到默认配置文件(由 Chrome 确定). MCP 服务器可以访问所选配置文件的所有打开窗口.
>

The Chrome DevTools MCP server will try to connect to your running Chrome instance. It shows a dialog asking for user permission.
Chrome DevTools MCP 服务器将尝试连接到您正在运行的 Chrome 实例. 它会显示一个对话框, 请求用户授权.

Clicking Allow results in the Chrome DevTools MCP server opening [developers.chrome.com](http://developers.chrome.com/) and taking a performance trace.
点击 "允许" 按钮将打开 Chrome 开发者工具 MCP 服务器并进行性能跟踪.

#### Manual connection using port forwarding
使用端口转发进行手动连接

You can connect to a running Chrome instance by using the `--browser-url` option. This is useful if you are running the MCP server in a sandboxed environment that does not allow starting a new Chrome instance.
您可以使用 `--browser-url` 选项连接到正在运行的 Chrome 实例. 如果您在不允许启动新 Chrome 实例的沙盒环境中运行 MCP 服务器, 这将非常有用.

Here is a step-by-step guide on how to connect to a running Chrome instance:
以下是连接到正在运行的 Chrome 实例的分步指南:

Step 1: Configure the MCP client
步骤 1: 配置 MCP 客户端

Add the `--browser-url` option to your MCP client configuration. The value of this option should be the URL of the running Chrome instance. `http://127.0.0.1:9222` is a common default.
在 MCP 客户端配置中添加 `--browser-url` 选项. 此选项的值应为正在运行的 Chrome 实例的 URL. http `http://127.0.0.1:9222` 是一个常见的默认值.

```json
{
    "mcpServers": {
        "chrome-devtools": {
            "command": "npx",
            "args": [
                "chrome-devtools-mcp@latest",
                "--browser-url=http://127.0.0.1:9222"
            ]
        }
    }
}
```

Step 2: Start the Chrome browser
步骤二: 启动 Chrome 浏览器

> Warning
> Enabling the remote debugging port opens up a debugging port on the running browser instance. Any application on your machine can connect to this port and control the browser. Make sure that you are not browsing any sensitive websites while the debugging port is open.
> 启用远程调试端口会在正在运行的浏览器实例上打开一个调试端口. 您计算机上的任何应用程序都可以连接到此端口并控制浏览器. 请确保在调试端口打开期间不要浏览任何敏感网站.
>

Start the Chrome browser with the remote debugging port enabled. Make sure to close any running Chrome instances before starting a new one with the debugging port enabled. The port number you choose must be the same as the one you specified in the `--browser-url` option in your MCP client configuration.
启动 Chrome 浏览器时, 请启用远程调试端口. 在启动新的 Chrome 浏览器并启用调试端口之前, 请确保关闭所有正在运行的 Chrome 实例. 您选择的端口号必须与您在 MCP 客户端配置的 `--browser-url` 选项中指定的端口号相同.

For security reasons, [Chrome requires you to use a non-default user data directory](https://developer.chrome.com/blog/remote-debugging-port) when enabling the remote debugging port. You can specify a custom directory using the `--user-data-dir` flag. This ensures that your regular browsing profile and data are not exposed to the debugging session.
出于安全考虑, [Chrome 要求您在启用远程调试端口时使用非默认的用户数据目录](). 您可以使用 `--user-data-dir` 标志指定自定义目录. 这样可以确保您的常规浏览配置文件和数据不会暴露给调试会话.

macOS

```shell
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-profile-stable
```

Linux

```shell
/usr/bin/google-chrome --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-profile-stable
```

Windows

```shell
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%TEMP%\chrome-profile-stable"
```

Step 3: Test your setup
步骤 3: 测试您的设置

After configuring the MCP client and starting the Chrome browser, you can test your setup by running a simple prompt in your MCP client:
配置好 MCP 客户端并启动 Chrome 浏览器后, 您可以通过在 MCP 客户端中运行一个简单的命令提示符来测试您的设置:

```
Check the performance of https://developers.chrome.com
```

Your MCP client should connect to the running Chrome instance and receive a performance report.
您的 MCP 客户端应连接到正在运行的 Chrome 实例并接收性能报告.

If you hit VM-to-host port forwarding issues, see the "Remote debugging between virtual machine (VM) and host fails" section in [`docs/troubleshooting.md`](https://github.com/lanzhiwang/ChromeDevTools-chrome-devtools-mcp/blob/learn-chrome-devtools-mcp-v1.1.1/docs/troubleshooting.md#remote-debugging-between-virtual-machine-vm-and-host-fails).
如果遇到 VM 到主机端口转发问题, 请参阅 [docs/troubleshooting.md]() 中的"虚拟机 (VM) 和主机之间的远程调试失败"部分.

For more details on remote debugging, see the [Chrome DevTools documentation](https://developer.chrome.com/docs/devtools/remote-debugging/).
有关远程调试的更多详细信息, 请参阅 [Chrome DevTools 文档]().

### Debugging Chrome on Android
在 Android 上调试 Chrome 浏览器

Please consult [these instructions](https://github.com/lanzhiwang/ChromeDevTools-chrome-devtools-mcp/blob/learn-chrome-devtools-mcp-v1.1.1/docs/debugging-android.md).
请参考[这些说明]().

## Known limitations
已知局限性

See [Troubleshooting](https://github.com/lanzhiwang/ChromeDevTools-chrome-devtools-mcp/blob/learn-chrome-devtools-mcp-v1.1.1/docs/troubleshooting.md).
参见[故障排除]().
