# Designcenter 2612 MCP 连接器

这是一个社区维护的 DeepSeek Harness 插件，将 DSH 通过本地 stdio 连接到 Siemens Designcenter 2612（NX）随软件安装的 MCP 服务器。本项目不是 Siemens 官方发布，不包含 Siemens 程序、CAD 文件、许可或凭据。

## 安装

1. 使用 Windows 和 Designcenter 2612。插件声明的 DeepSeek Harness 兼容范围是 `^0.3.0-rc.2 || ^0.4.0-rc.1`；`0.1.2` 已在 DSH `0.4.0-rc.1` 上更新兼容范围。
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

## 权限与数据

- 本插件按需加载官方服务提供的工具，**不是只读模式**，也不替代 Designcenter 的权限控制。读取信息时不要批准执行脚本、写入或更改设计的权限请求；修改操作请按需单次确认。
- 本地 stdio 只说明 DSH 与 MCP 进程之间的传输方式。工具结果可以进入 DSH 对话、日志和所选模型的上下文。仅在组织允许的模型与环境中处理企业设计数据。
- 不支持用此连接器替代对 Siemens 软件的授权，也不验证其他 NX 版本。

## English quick start

Install Designcenter 2612 on Windows and point `UGII_BASE_DIR` to its product root. The plugin declares DSH compatibility `^0.3.0-rc.2 || ^0.4.0-rc.1`; version `0.1.2` updates the range for DSH `0.4.0-rc.1`. In Designcenter, run `Start MCP Server` from the command search and confirm that `DcMcpServer.exe` is running. Install the release package in DSH Plugins, then open a new session and request a read-only work-part query on sample data. Tool loading is on demand, not a permission boundary. Designcenter governs granted capabilities. Tool results may be sent to your configured model provider.
