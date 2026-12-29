# Designcenter 2612 MCP 连接器

这是一个社区维护的 DeepSeek Harness 插件，将 DSH 通过本地 stdio 连接到 Siemens Designcenter 2612（NX）随软件安装的 MCP 服务器。本项目不是 Siemens 官方发布，不包含 Siemens 程序、CAD 文件、许可或凭据。

## 安装

1. 使用 Windows 和 Designcenter 2612。插件声明的 DeepSeek Harness 兼容范围是 `^0.3.0-rc.2 || ^0.4.0-rc.1`；`0.1.2` 已支持 DSH `0.4.0-rc.1`，`0.1.3` 增补下面的 MCP 排障指南。
2. 在启动 DSH 的环境中检查 `UGII_BASE_DIR`。它应指向 **2612 产品根目录**，而不是 `UGII` 子目录或者旧版 NX。下列命令应返回 `True`。如修改了 Windows 环境变量，请完整退出并重新启动 DSH。

   ```powershell
   if ($env:UGII_BASE_DIR) {
     Test-Path -LiteralPath (Join-Path $env:UGII_BASE_DIR 'UGII\dcmcpserver\DcMcpServer.exe') -PathType Leaf
   }
   ```

3. 在 Designcenter 2612 中启动 MCP 服务：在顶部命令搜索框输入 `Start MCP Server` 或 `MCP` 并执行，确认任务管理器出现 `DcMcpServer.exe`。如修改了 Designcenter 的 MCP 首选项，请按软件提示重启。只授予所需权限，建议先用非敏感的示例零件。
4. 下载 Release 的 `.tgz`，在 DSH「插件 → 添加插件」选择该本地包的绝对路径。请不要解压后安装仓库网页上传的源码文件。
5. 打开 DSH 新会话，请它加载 Designcenter 工具，并仅查询当前工作零件的名称，不执行修改。如果工具缺失，依次检查：插件管理器不再报告 `incompatible-version`；DSH 继承了正确的 `UGII_BASE_DIR`；Designcenter 中已执行 `Start MCP Server` 且 `DcMcpServer.exe` 正在运行。避免与另一个使用 `designcenter` 命名空间的 MCP 连接同时启用。

也可以从源码目录安装：将所有源码文件下载或克隆到同一目录，保留 `locale/en.json` 与 `locale/zh.json` 路径，再将含 `package.json` 的根目录加入 DSH 插件。GitHub 网页视图不保证保留文件夹结构，请优先使用 Release 压缩包。

## 工具数为 0 或明显偏少：完整重启 Designcenter

`dc_connection_status` 返回 `Connected to Designcenter. 0 tool(s) available.` 表示**连接器已经连上 Designcenter**，但本次会话没有可调用的业务工具。此时重复执行 `Start MCP Server` 不一定生效，因为工具权限属于会话设置，旧进程可能继续使用启动时读到的值。

在已获授权的环境中按以下顺序操作：

1. 打开 **用户默认设置 → 基本环境 → 常规 → MCP 服务器**。如确实需要由 AI 在当前会话执行操作，勾选 **允许实时操作记录执行**；保留逐步审批，不要为了方便打开“从文件路径执行”等不需要的权限。只做只读查询时不要扩大权限。
2. 确认设置并保存未完成的工作。
3. **完整退出所有 Designcenter 进程**（包括任务管理器中的 `ugraf.exe`），仅关闭 MCP 服务或重新点击启动按钮不等于重启。
4. 重新打开 Designcenter 和零件，在 **文件 → 实用工具** 中重新启用 MCP 服务器；或从命令搜索执行 `Start MCP Server`。
5. 重新查询 MCP 工具列表。公开接入项目的实测记录显示，权限正确生效后可见约 12 个会话工具，另加 1 个 `dc_connection_status`；实际数量仍受版本、当前应用模块和策略影响。

上述“修改权限后必须保存并完整重启 Designcenter”的步骤及 12+1 工具的实测来自社区项目 [498600589-byte/ug-mcp-quickstart](https://github.com/498600589-byte/ug-mcp-quickstart)，详见其[标准操作与排错](https://github.com/498600589-byte/ug-mcp-quickstart/blob/main/docs/setup.md)。该项目不是 Siemens 官方文档，本插件也不包含它的代码。

### 如何区分“旧权限”与后端错误

- DSH 管理的连接器或独立的 `DcMcpServer.exe` 默认会在临时目录写入 `dcmcp-designcenter-*.log`。需要更详细诊断时，仅在排障进程中设置 `DC_DIAGNOSTICS=1`、`DC_DIAGNOSTIC_LOGGING=true`、`DC_DIAGNOSTICS_VERBOSE=1`；`DC_LOG_FILE_PATH` 指向一个**目录**，不是日志文件名。
- 若日志只显示 `DC tools/list request returned an error response`，并且连接器提示 `MCP_REQUEST_EXECUTION_FAILED: 无法执行 MCP 请求`，说明连接器与 Designcenter 的管道握手成功，**是 Designcenter 后端在列出工具时返回了错误**，不是 DSH 缓存了空列表。`dc_connection_status` 是连接器本地状态工具，不能证明后端工具注册成功。
- 先按上面的完整重启步骤恢复权限；若重启后仍出现同样的后端错误，保留连接器日志并检查 Designcenter 自身的消息/错误日志。不要在工具数为 0 时继续声称 CAM 或建模操作已经完成。

## 权限与数据

- 本插件按需加载官方服务提供的工具，**不是只读模式**，也不替代 Designcenter 的权限控制。读取信息时不要批准执行脚本、写入或更改设计的权限请求；修改操作请按需单次确认。
- 本地 stdio 只说明 DSH 与 MCP 进程之间的传输方式。工具结果可以进入 DSH 对话、日志和所选模型的上下文。仅在组织允许的模型与环境中处理企业设计数据。
- 不支持用此连接器替代对 Siemens 软件的授权，也不验证其他 NX 版本。

## English quick start

Install Designcenter 2612 on Windows and point `UGII_BASE_DIR` to its product root. The plugin declares DSH compatibility `^0.3.0-rc.2 || ^0.4.0-rc.1`; version `0.1.2` supports DSH `0.4.0-rc.1`, and `0.1.3` adds the MCP troubleshooting guidance below. Install the release package in DSH Plugins, then open a new session and request a read-only work-part query on sample data. Tool loading is on demand, not a permission boundary. Designcenter governs granted capabilities. Tool results may be sent to your configured model provider.

### Zero or too few MCP tools

`Connected ... 0 tool(s) available` means the stdio connector reached Designcenter but no business tools are exposed in that session. Re-running `Start MCP Server` alone may not reload changed permissions. For authorized live work, enable **User Defaults → Basic Environment → General → MCP Server → Allow live journal execution**, keep step-by-step approval, save settings and work, **fully exit every Designcenter/`ugraf.exe` process**, reopen Designcenter and the part, then enable the MCP server again. The community [UG/NX Designcenter 2612 MCP quickstart](https://github.com/498600589-byte/ug-mcp-quickstart) and its [setup/troubleshooting guide](https://github.com/498600589-byte/ug-mcp-quickstart/blob/main/docs/setup.md) document this full-restart requirement and observed about 12 session tools plus `dc_connection_status` after the permissions took effect. That project is not an official Siemens document and its code is not included here.

For diagnosis, `DcMcpServer.exe` writes `dcmcp-designcenter-*.log` in the temporary directory. `DC_DIAGNOSTICS=1`, `DC_DIAGNOSTIC_LOGGING=true` and `DC_DIAGNOSTICS_VERBOSE=1` enable more detail; `DC_LOG_FILE_PATH` is a log **directory**, not a filename. A connector log containing `MCP_REQUEST_EXECUTION_FAILED` shows that the Designcenter backend rejected `tools/list` after a successful pipe handshake; it is not evidence of a DSH cache problem. If the error persists after a full restart, collect the connector and Designcenter-side error logs before treating tools as usable.
