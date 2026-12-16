<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/goze-dark.png">
    <img src="images/goze.png" alt="Goze" width="186">
  </picture>
  <h1 align="center">让 Claude 的使用成本更亲民</h1>
  <p align="center">已有代理，无需额外租用 VPS。</p>
  <p><a href="#下载状态"><img src="images/windows.png" width="194" alt="下载 Windows 版"></a></p>
  <p>Windows x64 体验版正在测试，暂未开放下载。</p>
</div>

<p align="center">
  <img src="images/workspace.png" alt="Goze 体验版工作台示例，环境就绪后可以打开项目" width="100%">
</p>

## 快速开始

Goze 在 Windows 上为你搭建本地 Linux 环境。开始前，请准备好代理配置和可使用 Claude Code 的账号。

1. **安装 Goze**　发布后，下载并安装 Windows x64 体验版。
2. **连接网络**　导入代理配置，选择节点并完成检查。
3. **打开项目**　新建「Claude 终端」，按提示登录。

<details>
<summary>我的电脑能运行 Goze 吗？</summary>

需要 Windows 10 22H2 或更新版本（x64）、WebView2、处理器虚拟化和 Windows 虚拟机监控程序平台。首次设置时可导入已有的 Debian 13 镜像，也可以按提示下载。

</details>

<details>
<summary>需要另外购买 VPS 吗？</summary>

不需要。工作环境在本机运行。Goze 不提供代理服务或 Claude 账号，使用 Claude Code 仍需联网并满足服务方的使用条件。打开本地项目后，终端中的改动会直接影响该文件夹中的文件。

</details>

## 下载状态

**当前为 v0.5.1-beta.1 体验版，尚未公开发布。** 发布后请在 GitHub 仓库 `goze0830/Goze` 的 Releases 页面查找标有 Pre-release 的 `v0.5.1-beta.1`，下载 Windows x64 安装程序、校验文件及对应的第三方材料。

安装请用 `Goze-0.5.1-beta.1-Setup-x64.exe`。应用内更新使用 `Goze-0.5.1-beta.1-Update-x64.zip`，由 Goze 自动下载和验证。请勿手动解压覆盖安装目录。

<details>
<summary>安装、校验与首次使用</summary>

1. 准备 Windows 10 22H2 或更新的 x64 系统、WebView2 运行时、处理器虚拟化和 Windows 虚拟机监控程序平台。为虚拟磁盘和项目预留空间。
2. 在安装包所在目录打开 PowerShell。将下方示例文件名换为实际下载的文件名，逐字核对同一版本 `SHA256SUMS.txt` 中的摘要。校验不符或签名无效时不要运行。

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\Goze-0.5.1-beta.1-Setup-x64.exe
   Get-AuthenticodeSignature -LiteralPath .\Goze-0.5.1-beta.1-Setup-x64.exe
   ```

3. 运行安装向导，确认程序和环境位置。首次打开后选择代理节点，检查连接。已有原始 Debian 13 镜像时可以从本机导入，Goze 会校验 SHA-512。缺少镜像时需要下载约 325 MiB，其他工具仍需联网。
4. 等待环境检查完成，再创建项目、打开终端或使用浏览器。如果代理中断，恢复原代理后再继续。卸载前请备份重要项目，选择“保留数据”可供重装后复用。

<img src="images/setup.png" alt="Goze 安装向导，示例使用 D 盘" width="690">

*安装界面示例使用示例盘符离屏渲染。实际位置取决于本机设置。*

</details>

<details>
<summary>更新和数据</summary>

版本号中的 `dev`、`alpha`、`beta` 分别表示开发版、内部测试版和体验版。正式版没有这些后缀，例如 `v0.5.1`。体验范围扩大后版本号保持不变，正式版会单独发布。Windows 应用列表可能显示内部数字，请以 Goze 设置中的公开版本号为准。

启用定向更新的版本无需注册更新账户。更新请求使用随机生成的设备密钥、系统和架构、版本号。服务保存派生编号、平台、分组、版本和下发情况。更新接口不需要项目内容、聊天记录或代理密码。使用浏览器、联网工具或专属邮箱时，相关请求会发送到相应的服务。

签名策略要求更新时，请先更新再继续。服务暂时不可用时，只有满足最近已验证策略、通过文件校验且未被撤回的本机版本才能离线启动。首次验证和未完成的强制更新可能需要恢复连接。

</details>

---

Goze 自研部分为闭源软件。本仓库提供产品介绍和版本信息，不包含 Goze 自研源码。第三方组件遵循各自的许可证。

<p align="center">
  基于 <a href="https://github.com/Lee-xeo/Claude-Cage">Claude Cage</a> 构建 · <a href="CHANGELOG.md">版本记录</a> · <a href="THIRD-PARTY.md">第三方声明</a> · <a href="README.en.md">English</a>
</p>
