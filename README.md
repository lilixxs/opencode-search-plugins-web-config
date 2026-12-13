# opencode-search-plugins-web-config

单文件可视化配置页：在浏览器里编辑 OpenCode 搜索插件 `opencode-search-plugin` 的配置，导出 JSONC 副本（新建配置带中英双语注释，导入配置保留原注释；未改动时与原文件逐字节一致）。
写给第一次配置这个插件的人。页面完全离线，不联网、不构建、不起本地服务，双击 `index.html` 即可用。

## 适用版本与前置

- OpenCode V2 + `opencode-search-plugin` **4.7.1**（上游仓库：`guotree/opencode-search-plugin`）。页面按该版本的配置键生成内容。
- 插件需单独安装，页面不负责安装：

  ```bash
  opencode plugin add opencode-search-plugin
  ```

- 页面只涉及两类上游配置键，不展开成字段大全：
  - `plugins`：数组。元素可为包名字符串，也可为 `{ "package": "...", "options": { "enable": [...], "disable": [...] } }`；同一渠道同时出现在 `enable` 与 `disable` 时，`disable` 优先。
  - `websearch.provider`：`"random"`（在已配置渠道中随机）、具体渠道 ID（如 `"osp-brave"`）、或 `false`（关闭）。

## 页面能做的三件事

交付物是仓库根目录的 `index.html`。页面只生成、编辑配置内容，不安装插件，也不代你写盘。

- **导入配置**：选择一个已存在的完整配置文件（`opencode.json` 或 `opencode.jsonc`，JSON/JSONC 均可，含注释），整份导入。原文件中的敏感值原样保留在页面里，不改写、不外发。
- **下载完整配置**：只导出一份 JSONC **副本**到本地，不会覆盖磁盘上的原文件。新建的配置带中英双语注释；导入的配置保留原注释原样（可能完全没有注释，即纯 JSON）；未做修改时，副本与原文件逐字节一致。
- **如何替换配置**：在页面内打开替换与回滚说明，按提示操作；本文「替换配置流程」是同一套步骤的书面版。

## 配置文件位置

OpenCode 同时支持 `opencode.json` 与 `opencode.jsonc`，全局与项目两级都可能存在；两级的 `plugins` 数组会按优先级合并，其余键不要假设会被合并。

| 级别 | Windows | macOS / Linux |
| --- | --- | --- |
| 全局 | `%USERPROFILE%\.config\opencode\opencode.json(c)` | `~/.config/opencode/opencode.json(c)` |
| 项目 | 项目根目录 `opencode.json(c)`，或 `.opencode\opencode.json(c)` | 项目根目录 `opencode.json(c)`，或 `.opencode/opencode.json(c)` |

只改你要改的那一个文件，全局与项目不要混用。

## 替换配置流程

1. **先备份**：复制一份原文件，例如 `opencode.json.bak`，或放进单独的备份目录；确认备份能正常打开。
2. **导入整份原文件**：点「导入配置」，选中要改的那个文件（全局或项目之一）。
3. **生成副本**：改完点「下载完整配置」，得到 JSONC 副本。
4. **核对差异**：用编辑器或 diff 工具逐项对比副本与原文件；应只多出或改动你需要的部分，其余键值、注释、顺序不能丢失；敏感值应与原文件完全一致。
5. **只在确认导入完整时才替换同一来源**：若导入报错、文件被截断、页面提示解析失败，或你不确定导入的是不是完整文件，就不要替换，改用手工只添加需要的键。
6. **避免双配置**：原文件是 `opencode.json`、副本存为 `opencode.jsonc` 时，把原 `opencode.json` 改名为备份（如 `opencode.json.bak`）。不要让 `.json` 与 `.jsonc` 同时以配置文件名存在，否则可能被重复加载。
7. **确认导入后外部没有变化**：替换前再打开原文件，确认这段时间里它没被编辑器、其他工具或 OpenCode 改过；行数或内容对不上，就重新备份、重新导入、重新比对。
8. **重启 OpenCode**：配置在启动时读取，改完要重启 OpenCode（CLI/服务）才生效。
9. **验证**：重启后在 `/connect` 里确认渠道与连接状态；`websearch.provider` 固定了具体渠道时，试一次搜索确认走的就是它。页面能生成配置，不等于插件已生效。
10. **回滚**：把备份文件名改回原名，删除或改名新加的 `.jsonc`，重启 OpenCode。

## 密钥与环境变量

API key 不写进 `opencode.json(c)`，用环境变量单独设置。

- 优先用 `/connect`：在 OpenCode 里连接渠道并填 key；`/connect` 的凭据优先于环境变量，环境变量只作兜底。
- 环境变量命名为 `OSP_<PROVIDER>_API_KEY`，例如 `OSP_BRAVE_API_KEY`（Brave）、`OSP_YDC_API_KEY`（You.com，可选）。
- 必须在同一个终端会话里设置变量再启动 OpenCode，新开的进程读不到旧会话的变量。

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

需要长期生效时，把变量写进系统/用户环境变量，然后重开终端。

- 只有你在页面里明确选择、且需要密钥的渠道，页面才要求填 key；没选的渠道不必填。
- 三个免密钥渠道：AnySearch、Keenable、You.com，不填 key 也能用。其余渠道不配 key 就不进入搜索池，不报错。
- 页面无法验证密钥：离线页面判断不了 key 是否正确、是否过期、额度是否用完，只能在 OpenCode 里实际搜索确认。

## 敏感值与页面能力边界

- 导入会把原文件里的敏感值（key、token 等）原样保留在页面内，页面不改写、不上传，也不会直接改写磁盘上的原配置文件。
- 导出的 JSONC 副本同样含这些明文。不要上传、分享或提交这份副本。
- 页面能做：本地解析、必填校验、生成 JSONC 副本（新建带中英双语注释，导入保留原注释，未改动时与原文件逐字节一致）。
- 页面不能做：联网校验密钥、安装插件、自动写回配置文件、保证与未来版本插件的字段一致。

## 字段核对

新增或修改字段前，对照目标版本（4.7.1）插件的配置解析代码核对：字段完整路径、类型、默认值、允许值。改动时注明所核对的上游版本或代码位置，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 单文件验证

1. 把 `index.html` 单独复制到一个空目录；
2. 用浏览器直接打开该副本；
3. 检查渲染与配置交互。

开发目录里能跑不算通过。

## 相关链接

- 本仓库 Issues：<https://github.com/lilixxs/opencode-search-plugins-web-config/issues>
- 本仓库 Pull Requests：<https://github.com/lilixxs/opencode-search-plugins-web-config/pulls>
- 上游插件：<https://github.com/guotree/opencode-search-plugin>
- OpenCode 配置文档：<https://opencode.ai/docs/config>
- OpenCode 插件文档：<https://opencode.ai/docs/plugins>

## 参与贡献

问题与改进请提 Issue，代码改动请提交 Pull Request，入口见「相关链接」。提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可

本项目以 MIT 许可发布，全文见 [LICENSE](LICENSE)。Copyright (c) 2026 lilixxs。
