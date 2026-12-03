# 06 · 远程主机与手机配对

[打开 Draw.io 流程图](06-remote-mobile.drawio)

**入口** 在 Orca 主机上生成访问链接或手机配对码。**结果** 客户端保存已验证的主机，并通过鉴权连接访问该主机上的工作区和会话。

| 阶段             | 发生什么                                                                                                                                     | 源码                                                                                                                                                                                                                                                     |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 桌面添加远程主机 | 在主机上生成访问链接，去另一台电脑的「添加服务器」粘贴。客户端先用 `status.get` 检查主机可达性、鉴权和兼容性，再交换设备凭据并保存主机。     | [生成访问链接](../../src/renderer/src/components/settings/runtime-environments/pairing/RuntimePairingUrlGenerator.tsx) · [验证与保存](../../src/main/ipc/runtime-environments/pairing/runtime-environment-pairing-verification.ts)                       |
| 手机生成配对码   | 选择局域网连接时只生成直连邀请。自动模式还需成功生成云中继（Orca Relay）邀请，失败时界面允许用户显式选择局域网方案。                         | [签发手机邀请](../../src/main/runtime/rpc/server/runtime-rpc-mobile-pairing.ts) · [连接选项](../../src/renderer/src/components/mobile/pairing/MobilePairingConnectionOptions.tsx)                                                                        |
| 手机接受邀请     | 扫码或粘贴后尝试直连。有中继邀请时同时尝试中继，由先通过检查的连接继续配对。按连接能力交换设备凭据，支持中继时还安装中继凭据，最后保存主机。 | [解析配对码](../../mobile/src/pairing/pairing.ts) · [手机配对编排](../../mobile/src/pairing/pre-profile-pairing-coordinator.ts)                                                                                                                          |
| 访问主机         | 客户端向已保存的主机发送远程过程调用（RPC）。主机按设备凭据及配对范围鉴权，限制手机可调用的方法，再执行请求或返回流式事件。                  | [桌面请求入口](../../src/main/ipc/runtime-environments/requests/runtime-environment-call.ts) · [手机直连接口](../../mobile/src/transport/rpc/direct-rpc-client.ts) · [主机请求分发](../../src/main/runtime/rpc/server/runtime-rpc-websocket-dispatch.ts) |

SSH 可作为已配对 Orca 主机的访问隧道。工作区直接由 SSH 主机执行时，走的是[工作区文档](02-workspace.md)里的 SSH 执行分支。[SSH 隧道入口](../../src/renderer/src/components/settings/runtime-environments/ssh-access/RuntimeSshAccessControl.tsx)
