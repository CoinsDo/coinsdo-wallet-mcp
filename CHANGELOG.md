# Changelog

本文件记录项目的所有重要变更。

## [v1.0.13] - 2026-12-15

### Added
- 新增**本地 API**（`src/localapi`）：MCP 主服务启动时并行监听一个仅本机可访问的 HTTP 接口（`127.0.0.1` + 系统随机端口），供 Polymarket Skill 脚本使用（stdio 模式下 MCP 连接被 Host 独占）。与传输方式无关，始终随主服务启动，启动失败仅记录日志不影响主服务。端口与令牌写入 `{数据目录}/run/{环境}/{用户}/local-api.json`（权限 `0600`，含 `port/token/pid/serverName/serverVersion/environment/startedAt`），主服务退出时自动删除
- 本地 API 三个端点：
  - `POST /v1/sign_typed_data`：提交完整 EIP-712 结构，通过白名单校验后复用 `send_contract_sign`（`signType=2`）链路创建 MPC 待审批签名请求，返回 `{requestId, status:"pending", expiresAt}`
  - `GET /v1/sign_requests/{requestId}`：轮询签名状态（`pending` / `approved` / `rejected` / `expired`），`approved` 时返回 65 字节 `r‖s‖v` 签名，**每个请求只下发一次**
  - `POST /v1/builder_sign`：仅允许为 Polymarket relayer 的 `POST /submit` 转发至 CoinsDo 服务器，返回 `POLY_BUILDER_API_KEY` / `POLY_BUILDER_PASSPHRASE` / `POLY_BUILDER_TIMESTAMP` / `POLY_BUILDER_SIGNATURE` 四个请求头（脚本需原样附加到 relayer 请求）；builder secret 不在本机，日志与响应均不出现 secret
- 本地 API 安全中间件：Bearer token 恒定时间比较、拒绝携带 `Origin` 请求头的浏览器跨站请求（CSRF）、请求体上限 1 MiB、panic 恢复、访问日志仅记 `method`/`path`
- 新增 EIP-712 白名单与结构校验（`eip712.go` / `order.go` / `batch.go` / `contracts.go`）：
  - 仅允许 `DepositWallet|TypedDataSign`（下单）、`DepositWallet|Batch`（授权/wrap/unwrap/redeem）、`ClobAuthDomain|ClobAuth`（换 CLOB 凭证）三种组合，`domain.chainId` 强制为 137
  - `types` 与 `primaryType` 自洽校验（字段名/类型非空、引用结构体必须已声明、兼容 `Call[]` 数组后缀）；签名内容中出现 `signatureType` 时强制为 3
  - 下单校验：外层 `verifyingContract` 为合法非零 Deposit Wallet、内层交易所 domain name/version 与合约绑定、maker=signer=Deposit Wallet、salt 为 bytes32 零值、builder 仅允许零值
  - 批量校验：合约白名单、`value` 必为 0、per-contract 函数选择符集合（approve/setApprovalForAll/wrap/unwrap/redeem/redeemPositions）、授权对象白名单、`wrap` 收款方必为本批 Deposit Wallet、`deadline` 不超过 15 分钟
- `shared/errors.go` 集中新增 `ErrLocalApi*` 系列与 `ErrSignRequestNotFound` 错误常量（当前共 25 条 `ErrLocalApi*`），本地 API 各类拦截原因均可枚举
- `src/localapi` 单元测试（`localapi_test.go` / `order_test.go` / `batch_test.go`）：覆盖路由与鉴权、CSRF、expiresAt 解析、签名一次性下发、三类 EIP-712 结构与 Batch/Order 各条拦截规则

### Changed
- Gas 询价与手续费计算改为**请求级 `netType` 透传**：`GetVetGasPrice` / `GetTransactionFeeUnit` 根据地址行或入参的 `netType` 判定主网/测试网，不再依赖进程级默认环境（涉及 `add_currency` / `add_nft_project` / `join_mpc_wallet` / `query_address_balance` / `get_address_balance` / `send_*` 等工具）
- dApp 签名交互返回待签内容：`send_contract_sign` 结果回填服务器 `TrxParams`，`_TransactionInfo` 输出 schema 新增 `signText` 字段（仅 `TEE_CRYPTO_TRANSACTION_SIGN` 类交易有值）
- 日志器未初始化时回退到 `slog.Default()`，消除启动窗口期与单元测试中的空指针
- README 新增《本地 API（Polymarket Skill 脚本）》章节：发现与鉴权、三个端点的请求/响应（含 `POLY_BUILDER_*` 四个请求头逐条说明）、EIP-712 白名单与校验规则、Polymarket 合约白名单表、安全边界
- README 修正工具名错误：第 13/14 节的 `get_nft_project` / `search_nft_project` 补上尾部 `s`（与 `tools/list` 一致，原写法会让 agent 调用不存在的工具名）；第 3 节 `>leave_mpc_wallet` 补齐引用块空格
- README 新增第 29 节 `get_gen_address_requests`（此前仅有工具、无接口文档），并在第 21 节响应表补 `signText` 字段；同时说明 `approval_transaction` 仅接受交易类 bundleId（传入地址派生审批单会返回 `[t_transaction_tee] record not found`，MCP 未提供派生单撤销入口，需在 App 端处理）
- `TOOLS_LIST.md` 按线上 `tools/list` 全量重新生成（27 → 29 个工具，补齐 `send_contract_transaction` / `send_contract_sign`），并新增「元信息」小节记录采集版本与采集方式；与 README 做字段级与枚举级比对，请求参数名称、必填标注、enum 取值全部一致
- 分页参数统一口径（仅涉 `get_addresses` / `get_transactions` / `get_gen_address_requests` 三个分页工具，其余工具本就无分页入参）：
  - 保持严格校验并显式化：`pageIndex` 与 `pageSize` **必须成对传**，只传其一直接拒绝（不补默认值）；校验门由 `> 0` 改为 `!= 0`，修复原先单传负数（如 `pageIndex=-1`）被跳过校验、静默落到存储层默认值的问题
  - 两者都未传时由 `applyPageDefaults` 按 `pageIndex=1`、`pageSize=20` 显式生效，使响应回显的 `pageIndex`/`pageSize` 与实际分页一致（此前回显为 0 而被 `omitempty` 省略）
  - `pageSize` 上限统一为 100（与 `ValidatePageParams`、`ErrInvalidPageSize` 及三个工具的 jsonschema 描述一致），超限拒绝而不截断
  - 三个工具的 `pageIndex`/`pageSize` 描述补上 “must be passed together with …”（mcp-go v1.3.0 的标签解析仅支持 `enum=` 与描述文本，因此约束以描述形式给出而非 `maximum=`）；`ValidatePageParams` 补充口径注释，README 在「Tool 工具」总则新增分页约定并将三处请求表标注为需成对传

### Fixed
- 修正 `get_gen_address_requests` 输出字段单位描述：`expireAfter` 原写为 “Seconds until the approval request expires”，实测为**剩余毫秒**（新建的 900 秒窗口地址派生审批单：17:55:01 返回 894372，17:55:43 返回 852079，35 秒下降 35576），现描述为毫秒倒计时并在 README 标注；同时补充 `createTime` 为 Unix 毫秒时间戳字符串

### Security
- **启动时自动收紧本地钱包库文件权限至 `0600`。** wallet-go 按进程 umask 创建 `{数据目录}/.data/{环境}/{用户名}/gorm.db`，默认 umask 022 下为 **0644（同机任意账号可读）**，而库表 `t_transaction_tee` 同行存有 `trx_params`（EIP-712 订单 / calldata 原文）与 `raw_hex`（65 字节签名），组合即可离线还原一笔可提交的已签名订单；本仓库对 `local-api.json`、master key、单实例锁均强制 0600，安全姿态不一致
  - 新增 `shared.HardenDbPermissions`（`src/shared/dbperms.go`），在 `handler.InitCfg` 打开数据库之后对 `gorm.db` 及其 `-wal` / `-shm` 伴生文件逐个 `chmod 0600`；启动日志新增确认行 `Database permissions: gorm.db:0600`，收紧失败仅告警不阻断启动
  - 口径：仅在当前权限宽于目标（存在任何 group/other 位或属主执行位）时改写，已合规或更严格（如 `0400`）一律跳过，因此幂等且**不会放宽任何文件**；缺失的伴生文件跳过（实测 `journal_mode=delete` 下仅有主库）；符号链接拒绝跟随；无关文件不受影响
  - 新增 `shared.DbPermissionViolations`（只读自检）与 `shared.DbPermissionReport`（日志片段）
  - 新增 `src/shared/dbperms_test.go` 防回归：11 个测试覆盖宽松权限必收紧（0644/0666/0640/0755/0777/0700）、严格态不被放宽、伴生文件同时处理且无关文件不动、幂等、缺失目录报错、符号链接拒绝、只读检查不改动文件、目标权限与文件名清单契约
  - 已知边界：仅在启动时刻收紧，运行期间库文件被外部放宽或 WAL 伴生文件新建时需重启才再次收紧；Windows 上 `os.Chmod` 无 POSIX 语义（需 ACL），对应测试在该平台 skip

### Removed
- `send_contract_sign` 删除 `signType=0`（signMessage，EIP-191 原始消息签名）：jsonschema 枚举收紧为 `1|2`，`ValidateSignType` 以同一口径拒绝（与其它非法值走同一枚举错误），工具描述与 README 不再出现该选项。原因：原始消息内容语义不可预判，可被用于任意挑战/授权文本，不符合 Polymarket 只签 EIP-712 的安全收敛方向

### ⚠️ 已知限制
- `POST /v1/sign_typed_data` 的 `addressId` 必须显式传入：Polymarket 活跃钱包 → MPC 地址的默认映射尚未实现
- `builder` 字段仅接受零值：CoinsDo builder code 确认之前，任何非零值一律 `blocked`
- 内存态签名请求不落盘：MCP 进程重启后 `requestId` 失效，脚本需重新发起（服务器上已创建的审批单仍需等待超时或人工处理）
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