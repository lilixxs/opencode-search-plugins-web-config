# opencode-search-plugins-web-config

这是 `opencode-search-plugin` 的配置页：仓库根目录的 `index.html`，样式和脚本都在里面。双击就能打开，完全离线，不构建、不起本地服务。
线上直接打开：<https://lilixxs.github.io/opencode-search-plugins-web-config/>。

## 适用版本

- OpenCode V2 + `opencode-search-plugin` 4.7.1，上游仓库 `guotree/opencode-search-plugin`。页面按这个版本的配置键生成内容。
- 插件要单独装，页面不负责安装：

  ```bash
  opencode plugin add opencode-search-plugin
  ```

- 页面只涉及两类配置键：
  - `plugins`：数组。元素可以是包名字符串，也可以是 `{ "package": "...", "options": { "enable": [...], "disable": [...] } }`。同一个渠道同时出现在 `enable` 和 `disable` 里，`disable` 生效。
  - `websearch.provider`：`"random"` 表示在已配置的渠道里随机；具体渠道 ID，例如 `"osp-brave"`，表示固定走它；`false` 关闭搜索。

## 配置文件位置

OpenCode 读 `opencode.json` 或 `opencode.jsonc`，全局和项目两级都可能存在。两级的 `plugins` 数组会按优先级合并，其余键不要假设也会合并。

| 级别 | Windows | macOS / Linux |
| --- | --- | --- |
| 全局 | `%USERPROFILE%\.config\opencode\opencode.json(c)` | `~/.config/opencode/opencode.json(c)` |
| 项目 | 项目根目录 `opencode.json(c)`，或 `.opencode\opencode.json(c)` | 项目根目录 `opencode.json(c)`，或 `.opencode/opencode.json(c)` |

一次只改一个文件，全局与项目不要混着改。

## 页面上的三个按钮

- 「导入配置」：把一份完整的配置文件整份读进页面，`opencode.json`、`opencode.jsonc` 都行，带注释也可以。
- 「下载完整配置」：把编辑结果作为 JSONC 副本存到本地，磁盘上的原文件不动。
- 「如何替换配置」：在页面里打开替换和回滚说明。

导出结果取决于配置怎么来的。新建的配置带中英双语注释。导入的配置保留原注释；原文件没写注释，导出的就是纯 JSON。什么都没改时，副本与原文件逐字节一致。

导入会把原文件里的敏感值原样带进页面。页面不改写这些值，不上传，也不会直接改磁盘上的原配置文件。

## 替换配置流程

1. 备份原文件。复制成 `opencode.json.bak`，或者放进单独的备份目录。备份完打开看一眼，确认文件没坏。
2. 点「导入配置」，把要改的那个文件整份导入。全局或项目只选一个。
3. 改完点「下载完整配置」，得到 JSONC 副本。
4. 拿编辑器或 diff 工具对比副本和原文件。这里只该多出或改动你要的那几处，其余键值、注释、顺序都不能丢。敏感值要和原文件一致。
5. 确认导入的是完整文件，才替换同一来源。导入报错、文件被截断、页面提示解析失败，或者你拿不准，就别替换，改成手工往原文件里加需要的键。
6. 原文件是 `opencode.json`、副本存成 `opencode.jsonc` 时，先把原 `.json` 改名备份，比如 `opencode.json.bak`。`.json` 和 `.jsonc` 不要同时以配置文件名存在，否则可能被重复加载。
7. 替换前再打开原文件看一次，确认这段时间里它没被编辑器、其他工具或 OpenCode 改过。行数或内容对不上，就重新备份、重新导入、重新比对。
8. 重启 OpenCode。配置在启动时读取，不重启不生效。
9. 重启后进 `/connect`，看渠道和连接状态。`websearch.provider` 固定了具体渠道时，搜一次，确认走的就是它。页面能生成配置，不代表插件已经生效。
10. 要回滚就把备份改回原名，删掉或改名新加的 `.jsonc`，再重启 OpenCode。

## 密钥与环境变量

API key 不写进 `opencode.json(c)`。到 `/connect` 里填，或者设环境变量。

`/connect` 里配的凭据优先，环境变量只作兜底。变量名是 `OSP_<PROVIDER>_API_KEY`，例如 `OSP_BRAVE_API_KEY`（Brave）、`OSP_YDC_API_KEY`（You.com，可选）。

变量要在同一个终端会话里设好，再在这个会话里启动 OpenCode。新开的窗口读不到上一个会话的变量。

PowerShell：

```powershell
$env:OSP_BRAVE_API_KEY = "EXAMPLE-BRAVE-KEY"
opencode
```

Bash：

```bash
export OSP_BRAVE_API_KEY="EXAMPLE-BRAVE-KEY"
opencode
```

想长期生效，把变量写进系统或用户环境变量，然后重开终端。

只有你在页面里明确选中、而且这个渠道需要密钥的，才要填 key。没选的不必填。

AnySearch、Keenable、You.com 三个渠道免密钥，不填也能用。其余渠道不配 key 就不进搜索池，也不报错。

离线页面判断不了 key 对不对、过没过期、额度还剩多少。要确认只能到 OpenCode 里真搜一次。

## 敏感值与能力边界

导入配置后导出的副本仍带着原文件里的明文。不要上传、分享，也不要提交进仓库。

页面能做三件事：本地解析配置、校验必填项、生成 JSONC 副本。新建的配置带中英双语注释，导入的保留原注释，没改动时与原文件逐字节一致。

页面不能联网校验密钥，不能装插件，不能自动写回配置文件，也不保证和以后版本的字段对得上。

## 字段核对

改字段之前，先拿 4.7.1 的配置解析代码核对完整路径、类型、默认值、允许值。改动说明里写清核对的是哪个版本或哪段代码，细节见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 单文件验证

把 `index.html` 复制到一个空目录，用浏览器直接打开这份副本，检查渲染和配置交互。在开发目录里能跑不算通过。

## 相关链接

- 本仓库 Issues：<https://github.com/lilixxs/opencode-search-plugins-web-config/issues>
- 本仓库 Pull Requests：<https://github.com/lilixxs/opencode-search-plugins-web-config/pulls>
- 上游插件：<https://github.com/guotree/opencode-search-plugin>
- OpenCode 配置文档：<https://opencode.ai/docs/config>
- OpenCode 插件文档：<https://opencode.ai/docs/plugins>

## 参与贡献

问题和改进提 Issue，代码改动提 Pull Request，入口在「相关链接」。动手之前读一遍 [CONTRIBUTING.md](CONTRIBUTING.md)，开发约束见 [AGENTS.md](AGENTS.md)。

## 许可

本项目以 MIT 许可发布，全文见 [LICENSE](LICENSE)。Copyright (c) 2026 lilixxs。
