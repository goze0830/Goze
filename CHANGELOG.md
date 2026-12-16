# 版本记录 · Changelog

## v0.5.1-beta.1 · 体验版 · Beta (unreleased)

- 主程序、安装向导、卸载向导和设置统一显示公开版本。体验版对应预发布标签，正式版单独构建。
- 发布后台核对签名清单中的公开版本和内部版本。更新中断后可续传，更新服务暂时不可用时按已验证的策略检查本机版本。
- 首次设置支持通过已配置的代理选源下载 Debian 镜像，完成后验证 SHA-512。

Goze and its installers now show the same public version. Beta builds use pre-release tags. Stable builds are packaged separately. Updates can resume after an interruption, and offline startup checks the last verified policy. Setup can select a Debian image source through the configured proxy and verify the SHA-512 digest.

## v0.5.0 · 历史开发版本 · Earlier development build

- 首次使用时检查环境和隔离状态。支持导入、校验和复用 Debian 13 镜像。
- 支持按设备分批更新、验证签名清单、撤回和启动失败回退。

Initial environment checks, verified Debian image reuse, staged delivery, signed withdrawals and startup recovery.
