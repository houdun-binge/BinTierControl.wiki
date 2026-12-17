<div align="center">

# BinTierControl 使用文档

**基于 EasyTier 2.7.1 的中心化组网控制、运维与桌面接入平台**

![Version](https://img.shields.io/badge/version-b1.0.0-2563eb?style=flat-square)
![EasyTier](https://img.shields.io/badge/EasyTier-2.7.1-2563eb?style=flat-square)
![Desktop](https://img.shields.io/badge/desktop-Windows%2010%20%7C%2011-0078d4?style=flat-square&logo=windows11&logoColor=white)
![License](https://img.shields.io/badge/license-Apache--2.0-475569?style=flat-square)

[主仓库](https://github.com/houdun-binge/BinTierControl) · [问题反馈](https://github.com/houdun-binge/BinTierControl/issues) · [快速开始](快速开始)

</div>

---

欢迎使用 **BinTierControl `b1.0.0`**。本项目是基于 EasyTier 2.7.1 的中心化组网平台，包含管理中心、业务控制面、受管中继网关与 Windows 桌面客户端。

平台将复杂的组网配置集中到中心：

- 客户端只使用中心下发或托管的服务器与配置；
- 管理员统一管理 EasyTier 服务器节点、服务器组、全局组网模式与用户等级权益；
- 用户登录后创建或加入已授权房间，再按需授权启动 TUN 内核完成组网；
- 服务器地址、网络密钥、peer URL、`machine_id`、令牌与 cookie 不进入客户端展示、通知、接口响应或审计。

## 推荐阅读顺序

1. **[快速开始](快速开始)**：从空环境启动中心、管理台和客户端，并完成第一次组网。
2. **[系统架构](系统架构)**：了解进程、数据表、配置下发路径与权限划分。
3. **[管理中心使用指南](管理台使用指南)**：完成全局策略、EasyTier 节点、服务器组、用户等级和审计操作。
4. **[客户端使用指南](客户端使用指南)**：完成登录、个人资料、建房、邀请、连接、成员管理与退出。
5. **[服务器节点与服务器组](服务器节点与服务器组)**：理解节点准入、服务器组与房间的动态绑定。
6. **[用户等级与配额](用户等级与配额)**：配置普通 / Plus / Pro、自定义等级、限时回退与权益范围。
7. **[部署与运维](部署与运维)**：准备 TLS、反向代理、备份恢复、指标、多实例和受管网关。
8. **[安全与隐私](安全与隐私)**：上线前核对不可突破的产品边界。
9. **[开发与测试](开发与测试)**：本地构建、自动化测试与真实进程验收。
10. **[常见问题](常见问题)**：排障与能力边界说明。

## 界面预览

以下截图来自当前源码的演示数据，不包含真实服务器地址、网络密钥、设备标识或令牌。

### 管理中心

![管理中心总览](https://raw.githubusercontent.com/houdun-binge/BinTierControl/master/wiki/images/admin-overview.png)

*总览：在线设备、房间、在线成员与账号指标；“在线成员”整卡可点击进入明细页。*

![全局组网模式](https://raw.githubusercontent.com/houdun-binge/BinTierControl/master/wiki/images/admin-global.png)

*全局：统一配置所有房间为 `P2P 优先` 或 `强制中继`；能力不足时锁定并说明原因。*

![EasyTier 服务器节点](https://raw.githubusercontent.com/houdun-binge/BinTierControl/master/wiki/images/admin-nodes.png)

*节点：仅管理管理员登记的 EasyTier 2.7.1 服务器节点，不混入用户设备。*

![服务器组](https://raw.githubusercontent.com/houdun-binge/BinTierControl/master/wiki/images/admin-server-groups.png)

*服务器组：节点只能通过服务器组参与组网；成员与启停变化会刷新全部绑定房间。*

![用户与等级](https://raw.githubusercontent.com/houdun-binge/BinTierControl/master/wiki/images/admin-users.png)

*用户与等级：账号状态、限时等级、房间上限、会话与重置密码。*

### 桌面客户端

![客户端登录](https://raw.githubusercontent.com/houdun-binge/BinTierControl/master/wiki/images/client-login.png)

*登录与注册门禁：未登录时不挂载主界面，支持记住登录状态与下次自动登录。*

![客户端房间页](https://raw.githubusercontent.com/houdun-binge/BinTierControl/master/wiki/images/client-room.png)

*房间页：选择服务器组创建或加入房间，显式进入房间后按需请求 UAC 并开始组网。*

![客户端房间成员](https://raw.githubusercontent.com/houdun-binge/BinTierControl/master/wiki/images/client-room-members.png)

*房间成员：系统、EasyTier 版本、最后在线、备注、固定/自动虚拟 IP 与成员管理。*

## 能力总览

| 能力 | 当前状态 | 入口 |
| --- | --- | --- |
| 中心账号、会话持久化、记住登录、自动登录校验 | 可用 | [客户端使用指南](客户端使用指南) |
| 创建/加入/退出/删除房间，邀请码一次性明文与审批 | 可用 | [客户端使用指南](客户端使用指南) |
| EasyTier 2.7.1 节点准入与受控探针 | 可用 | [服务器节点与服务器组](服务器节点与服务器组) |
| 服务器组动态绑定与房间配置刷新 | 可用；下次配置同步或重连生效 | [服务器节点与服务器组](服务器节点与服务器组) |
| 普通 / Plus / Pro 与自定义等级、限时回退 | 可用 | [用户等级与配额](用户等级与配额) |
| 成员详情、房主备注、固定虚拟 IP、冲突与回收 | 可用 | [客户端使用指南](客户端使用指南) |
| 全局 `P2P 优先` / `强制中继` 模式 | 可用；强制中继需满足部署能力门禁 | [部署与运维](部署与运维) |
| 登录、注册、邀请码、审批与好友申请共享限流 | 可用 | [安全与隐私](安全与隐私) |
| SSE 实时提示与轮询降级 | 可用 | [系统架构](系统架构) |
| 强制下线、账号禁用、会话全部下线 | 控制面会话已闭环；不保证已建立 P2P 即时断流 | [安全与隐私](安全与隐私) |
| 受管中继速率/流量额度 | 已实现且默认关闭；恶意客户端绕过边界未完全解决 | [部署与运维](部署与运维) |
| 审计 180 天保留、脱敏 CSV/JSONL 导出 | 可用 | [管理中心使用指南](管理台使用指南) |
| SQLite 在线备份与停机恢复 | 可用 | [部署与运维](部署与运维) |
| 真实 Tauri + Wintun + 公网 2.7.1 节点单客户端接入 | 已验收 | [开发与测试](开发与测试) |
| 两台受控主机的跨机 TUN 吞吐 | 未验证 | [开发与测试](开发与测试) |

## 版本说明

- 产品对外版本统一写为 **`b1.0.0`**；
- Cargo、Tauri 与 npm 元数据中的版本为合法 SemVer `1.0.0`；
- 桌面端固定使用 **EasyTier 2.7.1**，房间统一使用标准加密模式（`secure_mode=false`）；
- 更新源默认留空，未配置时不会访问旧发布渠道。

## 获取项目

- GitHub：<https://github.com/houdun-binge/BinTierControl>
- 主仓库文档入口：[README.md](https://github.com/houdun-binge/BinTierControl#readme)
- 使用与部署文档：本 Wiki 与仓库 `wiki/` 目录
- 运维脚本：仓库 `scripts/` 目录

## 最小使用路径

```text
管理员登记 EasyTier 2.7.1 节点
        ↓
创建服务器组并加入节点
        ↓
配置全局组网模式与用户等级
        ↓
用户登录桌面客户端，选择服务器组创建房间
        ↓
生成邀请码，受邀用户兑换并等待审批
        ↓
点击“进入房间”，UAC 授权后启动 TUN 内核
        ↓
验证在线成员、连接状态、固定虚拟 IP 与流量统计
```

完整步骤见 [快速开始](快速开始)。
