# CHANGELOG

> 状态：只追加。从 2026-10-30 起仓库不再打 tag（见 AGENTS.md 第 3 节），按日期记录合进 main 的改动。

## 未发布

- 新增 `renice.infra.v1.AgentService.Heartbeat`（一元心跳）与 `HeartbeatRequest` / `HeartbeatResponse`：agent 每 30 秒独立于 `Connect` 双向流发一次心跳并等待 ACK（单次超时 3 秒，按 1 / 2 / 4 秒指数退避重试 3 次，超时同时重建 `Connect` 流），服务端校验 token 对应主机存在且未删除后刷新主机活跃时间并返回 `server_time`；主机超过离线阈值（默认 2 分钟）既无 `Report` 也无 `Heartbeat` 才判定离线。背景：BGP / 网络抖动导致 `Connect` 双向流半开假死时无法及时发现与探活（2026-12-21）。

- 新增 `renice.sso.v1.SSOService.GetUserAvatar` / `UploadUserAvatar`（客户端流）与 `AvatarSnapshot` / `AvatarQuota` / `AvatarConstraints` 等消息，并在 `User` 追加 `avatar_version`：SSO 集中管理头像，JPEG / PNG / GIF / WebP（含动图），单文件不超过 5242880 字节，每个用户每个北京时间自然月 3 次、所有子服务共享；取消、失败、同图以及同 `request_id` 重试不扣次数。`GetUserAvatar` 用客户端凭据加来源 SSO 会话确认本人后返回额度；`UploadUserAvatar` 第一条消息是 header（含 `request_id`），之后按建议 64 KiB 分块，5 MiB 即 80 块，不是单个 5 MiB 的 unary 消息。背景：OJ / infra / template 等子服务不再各自维护头像，统一由 SSO 提供稳定地址 `/api/v1/avatars/{uid}?v={version}`（2026-11-25 ice 定）。

- `ExchangeCodeResponse` 增加 `sso_session_id`：来源 SSO 会话的关联 ID，调用方绑定进自己签的 AT / RT，之后按公开的共享 Redis 会话契约（`<session_key_prefix>:<sso_sid>`，值是规范十进制正整数 uid）只读验活，SSO 登出即失效；各服务仍自签 AT/RT，不新增逐请求验活 RPC，也不额外暴露 key 名、RT hash 或 token。同时更正 `ExchangeCode` 注释里「SSO 不参与调用方后续的会话」的说法。背景：子系统原来只认自己签的 AT/RT，SSO 退出并换号后仍能用旧会话继续访问（2026-11-11 ice 定）。

- 新增 `renice.sso.v1.SSOService.GetUserPreferences` / `UpdateUserPreferences`，并在 `ExchangeCodeResponse` 中增加 `preferences` 字段，用键值表（`map<string, string>`）读写跨服务统一偏好设置（第一期支持外观 `theme_mode` 与 `dark_ink`，后续新增键无需改动 proto）。背景：各子服务需要统一同步日夜模式与夜间字色预设，并支持动态扩容新设置项（2026-11-06 ice 定）。

- 新增发布单元 compose / env 文件的读取与在线改写命令（`ComposeFilesRead`、`ComposeFileWrite`）及结果（`ComposeFiles`、`ComposeFileWritten`），带文件摘要、git 状态与镜像变量检查；命令号段新增 60–69。背景：renice-infra 要在管理端直接改服务环境的 compose 与 .env。

- 新增 agent 命令通道信封及探测、日志、发布、构建、解析契约，明确角色、超时、取消、断线、凭据与探测指标白名单；PSI 增加 CPU full 可用性标记。

- Hello 登记增加预期会话代次比较并交换，延迟或并发的首次登记不能覆盖已成功登记的新会话；代次状态丢失时要求人工恢复。

- 为判题契约中 33 个嵌套消息及枚举字段补齐业务例子，并明确可缺省字段的省略场景。

- 明确租约到期硬边界与锁内实时时钟，首次回报和续约不等待后台回收；同身份的已完成回报优先返回幂等结果，取消优先返回停止信号。

- 修复判题机会话隔离：Hello 新增启动实例和会话代次，旧会话调用及延迟长轮询先拒绝；同次登记和领任务响应丢失重试保持幂等。

- 新增 `renice.judge.v1.JudgeService`：renice-oj 服务端给判题机（renice-judge 的 judgehost）用的拉模型接口。Hello（登记机器和槽位、自检）、Heartbeat（整机心跳 + 声明式预热 pin_set）、ClaimTask（长轮询领一个测试点）、RenewLease / ReportResult（fencing token 租约，回报幂等）、FetchBlob（按 sha256 流式拉文件）。背景：判题机不碰 renice-oj 的数据库，只认这份契约（ADR：renice-oj 0002）。

## 2026-10-30

- 新增 `renice.infra.v1.AgentService.Connect`：renice-infra（服务治理平台）的 agent 主动连服务端的双向流，握手（Hello / Welcome）、每 3 秒一次的主机与容器上报（Report / ReportAck，断线补传按 boot_id + seq 去重）、容器事件和主机静态信息。背景：agent 只出不进，命令以后也顺着这条流下发，本次只放采集需要的消息，发布、构建、探测、解析的命令在各自里程碑里加（ADR：renice-infra 0002）。
- 补充 `ContainerEvent` 的 event_seq / ContainerEventAck 确认去重语义；agent 持久化未确认队列、run_id 和序号，进程或机器重启后恢复补传，持久化状态丢失时告警并轮换 run_id；明确收到 `FAILED_PRECONDITION` 后停止自动重连。
- 不再发版本：各服务 `go get ...@main` 钉提交。`v0.1.0`、`v0.2.0` 两个 tag 保留。
- 注释：`ListGrants` 的 page_token 错误条件改成「不是规范的正整数十进制串」，和 renice-sso 的实现一致（原来写的「不是上一页返回的值」比实现严，renice-sso#19 CR 指出）。

## 未发布（已作为 v0.2.0 发布）

### 新增

- `renice.sso.v1.SSOService.GrantApp` / `RevokeApp` / `ListGrants`：自己管权限的服务（例如 renice-infra）把「谁可以使用我」推给 SSO，SSO 启动台据此给这些用户显示入口；`ListGrants` 按服务列出授权，给调用方对账，补上写失败的那几次。背景：各服务的权限由服务自己决定，SSO 只负责显示入口、不拦登录（2026-10-30 ice 定）。

### 变更

- 注释：`User.username` 改为字母开头、大小写字母 / 数字 / - / _、唯一性不区分大小写（renice-sso v0.1.0-alpha.1 起）；SSO 角色写成 sys / ops / admin / user（v0.1.0-alpha.2 起）。只改注释，不影响兼容。

## 0.1.0 — 2026-10-29

第一个发布版本，renice-sso v0.1.0 和接入它的服务都钉这个 tag。

### 新增

- `renice.sso.v1.SSOService.ExchangeCode`：用一次性 code 换用户身份。背景：各服务自己签发 AT/RT，SSO 只负责确认"这个人是谁"，所以对内只需要这一个接口（2026-10-28 定）。
- buf lint（`STANDARD` + `COMMENTS`）、buf breaking（`FILE`）与 CI。
- `ExchangeCode` 的注释写全处理顺序和错误码：secret 先于 code 校验（secret 错不消耗 code）、用户停用返回 PERMISSION_DENIED；例子里的域名从 sso.renice.cc 改成 renice.cc（SSO 部署在根域名，2026-10-29 定）。
