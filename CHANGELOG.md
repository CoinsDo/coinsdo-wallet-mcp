# Changelog

本文件记录项目的所有重要变更。

## [v1.0.13] - 2026-12-17

### Added
- **本地 API**（`src/localapi`）：MCP 主服务启动时并行监听一个仅本机可访问的 HTTP 接口（`127.0.0.1` + 随机端口），供 Polymarket Skill 脚本使用（stdio 模式下 MCP 连接被 Host 独占）。与传输方式无关，始终随主服务启动，失败仅记日志不影响主服务。端口与令牌写入 `{数据目录}/run/{环境}/{用户}/local-api.json`（权限 `0600`），主服务退出时自动删除
- 本地 API 三个端点：
  - `POST /v1/sign_typed_data`：提交完整 EIP-712 结构，白名单校验后复用 `send_contract_sign`（`signType=2`）链路创建 MPC 待审批签名请求
  - `GET /v1/sign_requests/{requestId}`：轮询签名状态（`pending`/`approved`/`rejected`/`expired`），`approved` 时返回 65 字节 `r‖s‖v` 签名，**每个请求只下发一次**
  - `POST /v1/builder_sign`：为 Polymarket relayer 的 `POST /submit` 转发至 CoinsDo 服务器，返回 `POLY_BUILDER_*` 四个请求头；builder secret 不在本机，日志与响应均不出现 secret
- 本地 API 安全中间件：Bearer token 恒定时间比较、拒绝携带 `Origin` 的跨站请求（CSRF）、请求体上限 1 MiB、panic 恢复、访问日志仅记 `method`/`path`
- EIP-712 白名单与结构校验（`eip712.go`/`order.go`/`batch.go`/`contracts.go`）：
  - 仅允许下单（`DepositWallet|TypedDataSign`）、授权/wrap/unwrap/redeem（`DepositWallet|Batch`）、换 CLOB 凭证（`ClobAuthDomain|ClobAuth`）三种组合，`domain.chainId` 强制为 137
  - `types` 与 `primaryType` 自洽校验；签名内容出现 `signatureType` 时强制为 3
  - 下单校验：`verifyingContract` 为合法非零 Deposit Wallet、内层交易所 domain 与合约绑定、maker=signer=Deposit Wallet、salt 为零值、builder 仅允许零值
  - 批量校验：合约白名单、`value` 必为 0、per-contract 函数选择符集合、授权对象白名单、`wrap` 收款方必为本批 Deposit Wallet、`deadline` 不超过 15 分钟
- `shared/errors.go` 集中新增 `ErrLocalApi*` 系列与 `ErrSignRequestNotFound` 错误常量，本地 API 各类拦截原因均可枚举
- `src/localapi` 单元测试：覆盖路由与鉴权、CSRF、签名一次性下发、三类 EIP-712 结构与 Batch/Order 各条拦截规则

### Changed
- Gas 询价与手续费计算改为**请求级 `netType` 透传**：按地址行或入参的 `netType` 判定主网/测试网，不再依赖进程级默认环境
- `send_contract_sign` 结果回填服务器 `TrxParams`，`_TransactionInfo` 输出新增 `signText` 字段（仅 `TEE_CRYPTO_TRANSACTION_SIGN` 类交易有值）
- 日志器未初始化时回退到 `slog.Default()`，消除启动窗口期与单元测试中的空指针
- 分页参数统一口径（`get_addresses`/`get_transactions`/`get_gen_address_requests`）：`pageIndex` 与 `pageSize` **必须成对传**，只传其一直接拒绝；两者都未传时按 `pageIndex=1`、`pageSize=20` 生效并回显；`pageSize` 上限统一为 100，超限拒绝而不截断
- README 新增《本地 API（Polymarket Skill 脚本）》章节与第 29 节 `get_gen_address_requests`，修正若干陈旧工具名/版本号示例；`TOOLS_LIST.md` 按线上 `tools/list` 全量重新生成（27 → 29 个工具）

### Fixed
- 修正 `get_gen_address_requests` 输出字段单位描述：`expireAfter` 实测为**剩余毫秒**（原误写为秒），并补充 `createTime` 为 Unix 毫秒时间戳字符串
- 修复进程被终止时关停不干净、本地 API 发现文件残留的问题：http 模式注册 `SIGINT`/`SIGTERM` 信号后转入 `httpServer.Shutdown`（上限 10s）；stdio 模式区分「被信号关停」与「真实故障」，前者按正常退出返回 `nil` 让 `defer` 链（发现文件删除、定时任务停止、单实例锁释放）完整执行；新增 `cmd/main/main_test.go` 锁定该判定
- 修复定时任务不同步 DApp 挂起单、挂起期间状态不刷新导致本地状态陈旧的问题：`logic.SyncTeePending` 新增 DApp 分支，并改为每轮按 bundleId 对本地全部 `PENDING_APPROVAL` 记录逐笔对账（单次上限 100 笔），四个 activity 分支统一改为首次见到某钱包时无条件同步一轮

### Security
- **启动时自动收紧本地钱包库文件权限至 `0600`、数据目录至 `0700`。** wallet-go 按 umask 创建 `gorm.db`（默认 0644，同机任意账号可读），而库表同行存有 `trx_params`（EIP-712 订单原文）与 `raw_hex`（65 字节签名），组合可离线还原已签名订单
  - 新增 `shared.HardenDbPermissions` / `shared.HardenDbDirPermissions`（`src/shared/dbperms.go`），对 `gorm.db` 及其 `-wal`/`-shm` 伴生文件、数据目录逐级收紧；仅在权限宽于目标时改写，幂等且**不放宽任何文件**，符号链接拒绝跟随
  - 新增 `src/shared/dbperms_test.go` + `src/shared/path_test.go` 防回归测试
  - 已知边界：仅在启动时刻收紧，运行期间被外部放宽需重启才再次生效；Windows 上 `os.Chmod` 无 POSIX 语义，对应测试在该平台 skip

### Removed
- `send_contract_sign` 删除 `signType=0`（signMessage，EIP-191 原始消息签名）：枚举收紧为 `1|2`。原因：原始消息内容语义不可预判，可被用于任意挑战/授权文本，不符合只签 EIP-712 的安全收敛方向

### ⚠️ 已知限制
- `POST /v1/sign_typed_data` 的 `addressId` 必须显式传入：Polymarket 活跃钱包 → MPC 地址的默认映射尚未实现
- `builder` 字段仅接受零值：CoinsDo builder code 确认之前，任何非零值一律 `blocked`
- 内存态签名请求不落盘：MCP 进程重启后 `requestId` 失效，脚本需重新发起
- 同一 MPC 钱包同时仅允许一笔挂起的 DApp 签名请求，重复发起会被服务器拒绝
- `sign_typed_data` 未注册为 MCP 工具，agent 不可通过 `tools/list` 调用


## [v1.0.12] - 2026-12-04

### Added
- 新增 `send_contract_sign` 工具：发起 DApp/合约消息的链下签名，`signType` 选择签名方式（`0` signMessage / `1` signPersonalMessage / `2` signTypedData）。仅创建 `PENDING_APPROVAL` 待审批的签名请求，需经 `approval_transaction` 审批，本身不上链、不消耗 Gas（非幂等）
- `send_contract_sign` 补充参数运行时校验：`signType` 枚举范围校验（0/1/2）、`signText` 非空校验，`signType` 的 jsonschema 输出为整数枚举

### Changed
- README / CHANGELOG 同步新增 `send_contract_sign` 接口文档，相关章节序号顺延


## [v1.0.11] - 2026-12-03

### Added
- 新增 `send_contract_transaction` 工具：发起合约调用（DApp 交互），支持携带 calldata 与可选的原生币 value，自动估算 Gas，交易创建后为 `PENDING_APPROVAL` 待审批状态，需经 `approval_transaction` 审批通过后才会真正上链
- 新增 `TOOLS_LIST.md`：完整导出所有 MCP 工具的 `tools/list` 输入/输出 schema，便于客户端与文档对照

### Changed
- 重构交易手续费计算逻辑：统一按币种 `decimals`（而非硬编码 6/18 精度）通过 `utils.GasPriceLimitToFee` 计算费用；链上 Gas 倍率（如 ARB1 ×1.1）改为直接作用于 `gasPrice` / `baseFee`，`GetCoinFee` / `GetNftFee` 参数结构相应调整
- `send_nft_transaction` 余额查询改用 `handler.GetAddressBalance`，并按币种精度重新计算
- `send_transaction` 移除 EVM 合约地址探测（`IsContract`）分支，统一 gas limit 估算；补全工具 annotations（destructive / 非幂等 / open-world）
- 优化 `send_contract_transaction` 工具 jsonschema 参数描述（统一英文 Required/Optional 风格、补充查询来源与语义说明）并在 README 新增该接口文档章节

### Removed
- 移除 ABI 服务相关配置 `AuthBaseUrl`：`status` 工具不再返回 `authBaseUrl` 字段，环境配置与初始化参数（`IsOpenAbi`）一并清理


## [v1.0.10] - 2026-10-26

### Security
- **[macOS] 修复钥匙串密钥可被任意程序无提示读取的严重漏洞。**
  旧版本使用 `security` CLI 并带有 `-A` 参数写入密钥，导致同用户下的任何进程均可通过命令行静默读取明文密钥。新版本移除了 `-A` 参数，并将底层实现切换为 `Security.framework` API（cgo），使钥匙串访问控制（ACL）严格绑定到 App 自身。
- **[macOS] 消除密钥在进程参数（argv）中泄露的风险。**
  不再通过 `security -w <secret>` 的方式在命令行传递密钥，避免被 `ps` 或其他进程监控工具捕获。

### Changed
- macOS 平台底层密钥存储由子进程调用 `/usr/bin/security` 改为基于 cgo 直接调用原生 `Security.framework` (`SecItemAdd` / `SecItemCopyMatching`)。
- 针对非 cgo 构建环境（`CGO_ENABLED=0`），提供降级实现，但移除了 `-A` 参数并改为通过 stdin 传输密钥，大幅降低了攻击面。

### ⚠️ 升级注意 / 迁移指南
- 由于底层实现改变，旧版本写入的钥匙串条目（已被 `-A` 标记为完全开放）不会自动收紧权限。
- **用户必须在升级后重新触发一次密钥的写入**（执行一次 `Store` 操作）。新实现会在写入前自动删除旧条目并重建，从而将 ACL 绑定至新的 App 进程。


## [v1.0.9] - 2026-10-19

### Added
- 新增 `get_gen_address_requests` 工具：查询 `add_address` 发起的派生审批状态（PENDING_APPROVAL / APPROVED / REJECTED / TIMEOUT 等），解决审批超时后 agent 无法感知结果的问题
- `get_wallet` / `get_wallets` 返回 `custodianSize`（成员数）与 `threshold`（审批门槛）
- `-clean-data` 支持 `-y` 参数跳过交互确认（便于脚本化），警告文案明确标注该操作会永久删除 agent 密钥分片
- `send_transaction` / `send_nft_transaction` 的 `toAddress` 参数新增格式校验（宽松模式：仅拦截空地址、字符集/长度明显非法等高置信错误，未知链与新格式不拦截，最终以后端链上校验兜底）
- 添加代币 `ARB1 - USDT0 0xFd086bC7CD5C481DCC9C85ebE478A1C0b69FCbb9`（仅新安装 MCP 服务有效，旧版本不受影响）

### Fixed
- 修复枚举参数 jsonschema 生成为 `"enum":["1|2"]` 单字符串的问题（netType / nftState / currencyType / status，共涉及 10 个工具），输出真正的数字/字符串枚举数组，兼容 Hermes 等严格 schema 校验的客户端
- 修复 `search_chains` 误用 `get_currencies` 参数 schema 导致 `currency` 参数缺失的问题
- `send_transaction` 返回结果补全 `netType` / `txType` 字段
- `query_address_balance` 修复 `addressId` 恒为 0 的问题
- `search_protocols` 修复搜索 ERC20 等非 NFT 协议返回空的问题
- search_currencies 支持传 `flag`（合约地址）模糊查询
- `join_mpc_wallet` 修复加入 MPC 钱包后本地 `status` 为空的问题（立即回填服务端返回状态）
- `add_address` 输出 schema 修正为实际返回结构，工具描述如实说明主币（走门限审批）与代币（复用 index 0 地址）的不同派生行为
- 启动失败提示移除不存在的 `[-r]` 参数，改为按 secure storage 故障场景给出准确的恢复指引

### Changed
- 安全存储跨平台改进（升级后首次启动可能仍有一次迁移提示，完成迁移后永久生效）：
  - macOS：Keychain 条目改用无应用访问限制的方式存取，彻底消除钥匙串授权弹窗；仅版本升级后首次启动可能弹出一次旧条目授权框，点击「始终允许 / Allow All」后自动迁移，此后不再弹窗；全新安装全程无窗
  - Linux / Docker：主密钥优先读取 `COINSDO_MASTER_KEY_FILE` 或 Docker secret `/run/secrets/coinsdo_master_key`，两者均未配置时首次启动自动生成；未配置时旧版本密文不兼容，需运行 `-clean-data` 清除数据后重新初始化；新增主密钥指纹检测，机器码变化或密钥文件被改动时启动即给出明确报错与恢复指引，不再输出晦涩的解密失败
  - Windows：DPAPI 加密与解密统一为用户范围（修复旧版加密用机器范围、解密用用户范围的不一致），旧格式密文首次读取时自动迁移；全程无任何弹窗，正常修改系统登录密码不影响存储的持久性
- `send_transaction` 的 `memo` 参数描述明确列出支持链与格式要求

### Deleted
- 删除 `OKT`、`HECO/HT`、`Fantom`、`DOT_OLD` 链（仅新安装 MCP 服务有效，旧版本不受影响）
- 删除 `Tron-USDC` 默认代币（仅新安装 MCP 服务有效，旧版本不受影响）

## [v1.0.8] - 2026-10-09

### Added
- 添加 `approval_transaction` 工具
- 添加 `custom_address_path` 工具

### Changed
- 调整部分工具请求参数描述信息、README.md


## [v1.0.7] - 2026-10-05

### Added
- 添加日志存储功能
- `send_transaction`工具添加`evmNonce`参数

### Changed
- 运行指令`-r`改成`-clean-data`
- `status`工具多返回`dataDir` 字段

### Fixed
- 修正 `send_transaction`工具`TRON`链交易失败问题


## [v1.0.6] - 2026-09-30

### Removed
- 删除 `claim_key_shard` 工具。移除原因：MCP服务定时任务自动处理key shard，移除该工具。

### Changed
- 优化工具返回列表数据结构

### Added
- tools工具参数添加验证逻辑


## [v1.0.5] - 2026-09-23

### Fixed
- 修正linux安全存储路径

## [v1.0.4] - 2026-09-23

### Removed
- 删除 `user_login` 工具

### Changed
- 修改服务名称成 `coinsdo-wallet-mcp`

### Fixed
- 修正交叉编译

## [v1.0.0] - 2026-09-18

### Added
- 首个正式版本