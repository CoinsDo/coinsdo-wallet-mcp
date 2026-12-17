# coinsdo-wallet-mcp

## MCP服务
> 基于 [mcp-go](https://github.com/mark3labs/mcp-go) 开发，服务名称 `coinsdo-wallet-mcp`。

> ##### 数据路径 
> macOS/darwin: `/Users/用户名/Library/Application Support/coinsdo-wallet-mcp/`
> 
> linux: `/home/用户名/.config/coinsdo-wallet-mcp/`

> ##### 本地钱包库权限
> 驱动按进程 umask 创建 `{数据路径}/.data/{环境}/{用户名}/gorm.db`（默认 umask 022 下为 0644，同机其他账号可读），而库内 `t_transaction_tee` 同表存有订单原文 `trx_params` 与签名 `raw_hex`。因此服务在启动打开数据库后会自动将其及 `-wal` / `-shm` 伴生文件收紧为 `0600`（仅属主可读写），与 `local-api.json`、master key、单实例锁保持一致，启动日志可见确认行 `Database permissions: gorm.db:0600`
> 
> 数据目录本身（从 `.data/{环境}/{用户名}` 逐级上到数据路径根）同步收紧为 `0700`；全新安装直接按 `0700` 创建，旧安装遗留的 `0755` 会在下次启动时逐级收紧。请勿手工放宽上述文件与目录权限，已有更严格权限（如文件 `0400`、目录 `0500`）不会被被动放宽

## 启动服务
```cmd
service              # 默认：stdio + prod
service -e test      # stdio + test
service -t http      # http + prod
```

```cmd
-v  查看版本
-clean-data  ⚠️️Clean all local data (database, logs, secure password)⚠️
-e  运行环境 (test, prod) [默认: prod]
-t  传输方式 (stdio, http) [默认: stdio]
-p  HTTP 端口（仅 http 模式）[默认: 8080]
```

> 无论 stdio 还是 http 模式，启动时都会额外监听一个仅本机的《本地 API》，供 Polymarket Skill 脚本调用，详见下文。

## 客户端调用

### 一、HTTP 模式

#### 1. 初始化，获取 Session ID

##### Request
```cmd

curl -i -X POST http://localhost:8080/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 0,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "clientInfo": {
        "name": "curl-client",
        "version": "1.0.0"
      }
    }
  }'
```

##### Response
```text
Header 响应头包含 Mcp-Session-Id
```
```json
{
  "Mcp-Session-Id": "mcp-session-49803ae2-5173-486b-9a4b-97458755ed42"
}
```
```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": "2025-11-25",
    "capabilities": {
      "logging": {},
      "tools": {
        "listChanged": true
      },
      "tasks": {
        "list": {},
        "cancel": {},
        "requests": {
          "tools": {
            "call": {}
          }
        }
      }
    },
    "serverInfo": {
      "name": "coinsdo-wallet-mcp",
      "version": "v1.0.13"
    }
  }
}
```

#### 2. 列出工具（携带 Session ID）
##### Request
```cmd
curl -X POST http://localhost:8080/mcp \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: mcp-session-49803ae2-5173-486b-9a4b-97458755ed42" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {}
  }'
```
##### Response
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "annotations": {
          "readOnlyHint": false,
          "destructiveHint": false,
          "idempotentHint": false,
          "openWorldHint": true
        },
        "description": "Add a blockchain address to an MPC wallet. Behavior: If 'custom_address_path' is not enabled, the address index defaults to 0; if an address already exists, it will not be added again. If 'custom_address_path' is enabled, the address index will automatically increment upon addition.",
        "inputSchema": {
          "additionalProperties": false,
          "properties": {
            "currencyId": {
              "description": "Required, Currency id, use get_currencies or search_currencies to find",
              "type": "integer"
            },
            "walletId": {
              "description": "Required, Wallet id, use get_wallets to find",
              "type": "integer"
            }
          },
          "required": [
            "walletId",
            "currencyId"
          ],
          "type": "object"
        },
        "name": "add_address",
        "outputSchema": {
          "additionalProperties": false,
          "properties": {
            "results": {
              "additionalProperties": false,
              "description": "Per-currency derivation request results",
              "properties": {
                "bundleId": {
                  "type": "string"
                },
                "existed": {
                  "type": "integer"
                },
                "failed": {
                  "type": "integer"
                },
                "pending": {
                  "type": "integer"
                },
                "success": {
                  "type": "integer"
                }
              },
              "required": [
                "bundleId",
                "success",
                "existed",
                "failed",
                "pending"
              ],
              "type": [
                "null",
                "object"
              ]
            }
          },
          "required": [
            "results"
          ],
          "type": "object"
        }
      },
      {},
      {}
    ]
  }
}
```

> 示例只展示按名称排序后的第一个工具（`add_address`），其余以 `{}` 省略；当前共 29 个工具，完整输入/输出 schema 见 [TOOLS_LIST.md](TOOLS_LIST.md)。


## 本地 API（Polymarket Skill 脚本）

> MCP 主服务启动时会**并行**启动一个仅本机可访问的 HTTP 接口，供 Polymarket Skill 脚本直接发起签名与获取 builder 请求头。
> 存在原因：stdio 模式下 MCP 连接被 Host 独占，脚本无法复用同一连接；该接口与 `-t stdio / http` 无关，始终随主服务启动，启动失败仅记录日志，不影响 MCP 主服务。

### 发现与鉴权

| 项目 | 说明 |
|-|-|
| 监听地址 | 仅 `127.0.0.1`，端口由系统随机分配（`127.0.0.1:0`） |
| 发现文件 | `{数据目录}/run/{环境}/{用户名}/local-api.json`，权限 `0600` |
| 文件字段 | `port` `token` `pid` `serverName` `serverVersion` `environment` `startedAt` |
| 认证 | 每个请求需带 `Authorization: Bearer <token>`，token 恒定时间比较，不匹配返回 `401` |
| CSRF | 携带 `Origin` 请求头的跨站请求一律 `403` |
| 请求体上限 | 1 MiB |
| 访问日志 | 只记录 `method` / `path`，不记录签名内容、响应体与 secret |
| 生命周期 | 主服务退出时删除发现文件；签名请求仅存内存，进程重启后 `requestId` 全部失效，脚本需重新发起 |

```cmd
# 读取端口与 token（macOS / test 环境示例）
cat "$HOME/Library/Application Support/coinsdo-wallet-mcp/run/test/coinsdo/local-api.json"

curl -s -X POST "http://127.0.0.1:${PORT}/v1/sign_typed_data" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"typedData": { ... }, "addressId": 102, "expiresAt": 1797248279}'
```

路由一览：

| 方法 | 路径 | 用途 |
|-|-|-|
| POST | `/v1/sign_typed_data` | 提交 EIP-712 签名请求（进入 MPC 真人审批） |
| GET | `/v1/sign_requests/{requestId}` | 轮询签名状态，`approved` 时取回签名 |
| POST | `/v1/builder_sign` | 为 Polymarket relayer `POST /submit` 获取 `POLY_BUILDER_*` 四个请求头 |

### POST /v1/sign_typed_data

#### Request

| 字段 | 类型 | 必填 | 说明 |
|-|-|-|-|
| typedData | object | 是 | 完整 EIP-712 结构：`domain` / `types` / `primaryType` / `message` |
| addressId | int | 是 | 签名地址ID，参考 `get_addresses` 或 `search_addresses`。「默认 Polymarket 钱包」映射尚未实现，现阶段必须显式指定 |
| expiresAt | int | 否 | Unix 秒（兼容毫秒量级）；实际有效期取它与 `now + 15 分钟` 中较早者；必须晚于当前时间，否则 `400` |

#### Response

```json
{"requestId": "sr_62171c3fb2f6b06e16117aebec66b754", "status": "pending", "expiresAt": 1797248279}
```

| 场景 | HTTP | 返回体 |
|-|-|-|
| 通过白名单校验，已创建 MPC 待审批签名请求 | `200` | `{requestId, status:"pending", expiresAt}` |
| EIP-712 不在白名单或字段校验不通过 | `400` | `{status:"blocked", reason:"..."}` |
| body 非 JSON / `addressId` 缺失 / `expiresAt` 非法 | `400` | `{error:"..."}` |
| 未登录（读不到本地安全存储口令） | `403` | `{error:"not logged in"}` |
| 服务器创建审批单失败（如该钱包已有挂起的 DApp 签名单） | `502` | `{error:"..."}` |

内部复用 `send_contract_sign`（`signType=2`）链路：只创建待审批的签名请求，**本身不上链、不消耗 Gas**，非幂等。校验不通过时在创建任何审批单之前就返回，不会占用钱包的挂起槽位。`typedData` 内容不写入日志。

### GET /v1/sign_requests/{requestId}

#### Response

| status | 附加字段 | 说明 |
|-|-|-|
| `pending` | - | 等待 App 端 MPC 审批，建议 1～2 秒轮询 |
| `approved` | `signature` | 65 字节 `r‖s‖v`（`0x` + 132 字符十六进制）。**签名只下发一次**，同一 `requestId` 再次请求只返回 `status` |
| `rejected` | `reason` | 服务器侧为 REJECTED / ERROR / REVOKED，文案 `signature request rejected` 等 |
| `expired` | - | 本地已超过 `expiresAt`，或服务器侧审批超时（TIMEOUT） |

* 本地过期判定优先：超过 `expiresAt` 后才到达的批准一律作废，返回 `expired`
* 同步服务器状态失败时保持 `pending` 语义，让脚本下一轮继续轮询，不返回错误
* `requestId` 未知或进程已重启：`404` `"sign request not found"`

### POST /v1/builder_sign

#### Request

| 字段 | 类型 | 必填 | 说明 |
|-|-|-|-|
| method | string | 是 | 只允许 `POST`（大小写不敏感） |
| path | string | 是 | 只允许 `/submit`（Polymarket relayer 下单端点） |
| body | object/string | 是 | 将要提交给 relayer 的原样请求体，签名即针对该 body 计算 |

#### Response

```json
{
  "headers": {
    "POLY_BUILDER_API_KEY": "...",
    "POLY_BUILDER_PASSPHRASE": "...",
    "POLY_BUILDER_TIMESTAMP": "...",
    "POLY_BUILDER_SIGNATURE": "..."
  }
}
```

| 请求头 | 说明 |
|-|-|
| `POLY_BUILDER_API_KEY` | Polymarket Builders 计划签发给 CoinsDo 的 builder 标识 |
| `POLY_BUILDER_PASSPHRASE` | 与 api key 配对的口令（可随头下发，不等于 secret） |
| `POLY_BUILDER_TIMESTAMP` | 服务端生成的签名时间戳，relayer 会校验时效，不得本地改写或复用旧值 |
| `POLY_BUILDER_SIGNATURE` | 服务端用 builder `secret` 对本次 `method` / `path` / `body` 计算的 HMAC-SHA256 |

四个头需**原样**附加到 relayer 的 `POST /submit` 请求（本地不解析、不改写、不入库）。本机只做 `POST /submit` 与 body 非空的纵深防御；归属校验在服务器侧：builder `secret` 只存在于 CoinsDo 服务器，服务端会校验当前 CoinWallet 用户身份、订单字段与签名地址 / Deposit Wallet 的归属关系并按用户限流，通过后才用 `secret` 计算 HMAC。本机内存、日志与响应中均不出现 secret。不满足 `POST /submit` 的请求本地直接 `400`；转发失败或返回空头 `502`。

### 允许的 EIP-712 结构

仅以下 `domain.name` + `primaryType` 组合可签名，其余一律 `blocked`：

| domain.name | primaryType | 用途 |
|-|-|-|
| `DepositWallet` | `TypedDataSign` | 下单（内层为交易所 Order） |
| `DepositWallet` | `Batch` | 授权 / wrap / unwrap / redeem |
| `ClobAuthDomain` | `ClobAuth` | 换取 CLOB API 凭证（仅初始化时使用一次） |

通用约束：

* `domain.chainId` 必须为 `137`（Polygon 主网，兼容数字与字符串写法）
* `types` 与 `primaryType` 必须自洽：`primaryType` 需在 `types` 中且有非空字段列表；每个结构体字段 `name` / `type` 非空；被引用的结构体类型（含 `Call[]` 等数组后缀）必须已声明；`EIP712Domain` 若出现在 `types` 中不得为空
* 签名内容中（顶层或 `contents` 内）若出现 `signatureType`，必须为 `3`（POLY_1271 / Deposit Wallet）
* EIP-191 原始消息签名不在允许范围内：MCP 侧 `send_contract_sign` 的 `signType` 也已删除 `0`，只保留 `1` / `2`

下单（`DepositWallet|TypedDataSign`）额外校验：

* 外层 `domain.verifyingContract` 必须是合法非零地址，即该用户的 Deposit Wallet
* 内层交易所 `domain.name` 固定为 `Polymarket CTF Exchange`，`verifyingContract` 必须在交易所白名单内
* 内层 `version` 与交易所绑定：V2 交易所为 `3`，Standard / Neg Risk 交易所为 `2`
* `maker` 与 `signer` 都必须等于外层 `domain.verifyingContract`
* `salt`（如出现）必须是 bytes32 零值
* `builder`（如出现）必须是零值；CoinsDo builder code 确认之前，任何非零值一律拦下，防止被挂第三方收费

批量（`DepositWallet|Batch`）额外校验：

* `message` 必须携带 `wallet`、`deadline` 与非空 `calls` 数组，且 `wallet` 必须等于 `domain.verifyingContract`
* `deadline` 必须晚于当前时间且不超过 15 分钟
* 每条 `call`：`target` 必须在合约白名单内；`value` 必须为 0；`data` 必须是带 4 字节选择符的 `0x` 十六进制 calldata，且该函数在此合约上被允许
* `approve` / `setApprovalForAll` 的授权对象（spender / operator）也必须在合约白名单内
* `wrap` 的收款地址只能是本批次的 Deposit Wallet（`unwrap` 的收款地址按规格由 App 审批页校验，本地不拦截）

### Polymarket 合约白名单（Polygon 137）

| 合约 | 地址 | 允许作为 Batch 调用目标 | 允许的函数 |
|-|-|-|-|
| USDC.e | `0x2791bca1f2de4661ed88a30c99a7a9449aa84174` | 是 | `approve` |
| pUSD | `0xc011a7e12a19f7b1f670d46f03b03f3342e82dfb` | 是 | `approve` |
| Collateral Onramp | `0x93070a847efef7f70739046a929d47a521f5b8ee` | 是 | `wrap` |
| Collateral Offramp | `0x2957922eb93258b93368531d39facca3b4dc5854` | 是 | `unwrap` |
| Conditional Tokens (CTF) | `0x4d97dcd97ec945f40cf65f87097ace5ea0476045` | 是 | `setApprovalForAll` `redeemPositions` |
| Position Manager | `0x006f54f7f9a22e0000cc2ab60031000000ae9fef` | 是 | `setApprovalForAll` |
| V2 Router | `0x12121212006e4cd160d18e3f00711da5c3372600` | 是 | `redeem` |
| CTF Collateral Adapter | `0xada100db00ca00073811820692005400218fce1f` | 是 | `setApprovalForAll` `redeemPositions`（普通市场） |
| Neg Risk CTF Adapter | `0xada2005600dec949baf300f4c6120000bdb6eaab` | 是 | `setApprovalForAll` `redeemPositions`（neg-risk 市场） |
| V2 Exchange | `0xe3333700ca9d93003f00f0f71f8515005f6c00aa` | 否 | 仅作 Order 内层交易所 / 授权对象 |
| Standard Exchange | `0xe111180000d2663c0091e4f400237545b87b996b` | 否 | 同上 |
| Neg Risk Exchange | `0xe2222d279d744050d28e00520010520000310f59` | 否 | 同上 |
| Neg Risk Adapter | `0xd91e80cf2e7be2e162c6513ced06f1dd0da35296` | 否 | 同上 |
| Deposit Wallet Factory | `0x00000000000fb5c9adea0298d729a0cb3823cc07` | 否 | 仅作为白名单地址出现 |
| Deposit Wallet Beacon | `0x7a18edfe055488a3128f01f563e5b479d92ffc3a` | 否 | 仅作为白名单地址出现 |

### 安全边界

* 只做「签名」与「取 builder 头」，不上链、不发送任何交易、不导出私钥或密钥分片
* 白名单校验在调用安全存储与出网之前完成，`blocked` 不产生任何 MPC 审批单
* 签名请求有效期硬上限 15 分钟，签名只下发一次，内存态记录会随超期回收
* `ClobAuth` 仅做结构与链校验，不校验字段值；该结构只用于换取 CLOB API 凭证
* 该能力未注册为 MCP 工具，agent 无法通过 `tools/list` 调用；等价链路为 MCP 的 `send_contract_sign`（`signType=2`）


## Tool 工具

* Header 请求头需携带 Session ID
* 仅 status 不需登录可访问
* 分页约定（`get_addresses` / `get_transactions` / `get_gen_address_requests` 三个工具口径完全一致）：
    * `pageIndex` 与 `pageSize` **必须成对传**：要么都不传（按 `pageIndex=1`、`pageSize=20` 处理），要么同时传且 `pageIndex >= 1`、`1 <= pageSize <= 100`
    * 只传其一会被拒绝（报 `page index must be greater than 0: 0` 或 `page size must be between 1 and 100: 0`），不会补默认值
    * `pageSize` 超过 100 一律拒绝，不做静默截断
    * 响应除 `items` 外回显 `pageIndex`、`pageSize`、`total`（`total` 为符合条件的总条数，可用来判断是否还有下一页）


### 1、查看状态
> status

#### Request
```cmd
curl -X POST http://localhost:8080/mcp \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: mcp-session-49803ae2-5173-486b-9a4b-97458755ed42" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "status"
    }
  }'
```

#### Response

| 字段              | 类型     | Null | 示例值                                                               | 描述                                |
|-----------------|--------|------|-------------------------------------------------------------------|-----------------------------------|
| transportType   | string | 否    | `stdio` `http`                                                    | Transport type                    |
| environmentName | string | 否    | `dev` `test` `prod`                                               | Environment name                  |
| ServerName      | string | 否    | `coinsdo-wallet-mcp`                                              | MPC钱包服务名称                         |
| ServerVersion   | string | 否    | `v1.0.13`                                                         | MPC钱包服务版本                         |
| dbVersion       | string | 否    | `1.0.0+100`                                                       | 当前数据库版本                           |
| latestDbVersion | string | 否    | `1.0.3+130`                                                       | 最新数据库版本                           |
| mainBaseUrl     | string | 否    | `https://merchant.coinsdo.com/coinsdo/wallet`                     | Mainnet api base url              |
| testBaseUrl     | string | 否    | `https://merchant.coinsdotest.com/coinsdo/wallet`                 | Testnet api base url              |
| teeBaseUrl      | string | 否    | `https://merchant.coinsdotest.com/coinsdo/tee`                    | Mpc service api base url          |
| clientName      | string | 否    | `curl-client`                                                     | Client name                       |
| clientVersion   | string | 否    | `1.0.0`                                                           | Client version                    |
| dataDir         | string | 否    | mac: `/Users/用户名/Library/Application Support/coinsdo-wallet-mcp/` | Local data storage directory path |

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"transportType\":\"http\",\"environmentName\":\"test\",\"ServerName\":\"coinsdo-wallet-mcp\",\"ServerVersion\":\"v1.0.13\",\"dbVersion\":\"2.0.32+1475\",\"latestDbVersion\":\"2.0.32+1475\",\"mainBaseUrl\":\"https://merchant.coinsdo.com/coinsdo/wallet\",\"testBaseUrl\":\"https://merchant.coinsdotest.com/coinsdo/wallet\",\"teeBaseUrl\":\"https://merchant.coinsdotest.com/coinsdo/tee\",\"clientName\":\"curl-client\",\"clientVersion\":\"1.0.0\",\"dataDir\":\"/Users/用户名/Library/Application Support/coinsdo-wallet-mcp\"}"
      }
    ],
    "structuredContent": {
      "transportType": "http",
      "environmentName": "test",
      "ServerName": "coinsdo-wallet-mcp",
      "ServerVersion": "v1.0.13",
      "dbVersion": "2.0.32+1475",
      "latestDbVersion": "2.0.32+1475",
      "mainBaseUrl": "https://merchant.coinsdo.com/coinsdo/wallet",
      "testBaseUrl": "https://merchant.coinsdotest.com/coinsdo/wallet",
      "teeBaseUrl": "https://merchant.coinsdotest.com/coinsdo/tee",
      "clientName": "curl-client",
      "clientVersion": "1.0.0",
      "dataDir": "/Users/用户名/Library/Application Support/coinsdo-wallet-mcp"
    }
  }
}
```


### 2、加入MPC钱包
> join_mpc_wallet

#### Request

| 字段             | 类型     | 必填 | 示例值         | 描述         |
|----------------|--------|----|-------------|------------|
| invitationCode | string | 是  | `WERWSF`    | 钱包邀请码      |
| custodianName  | string | 是  | `Hermes AI` | 你在钱包中的显示名称 |


#### Response

| 字段         | 类型     | Null | 示例值          | 描述   |
|------------|--------|------|--------------|------|
| walletId   | int    | 否    | `12`         | 钱包ID |
| walletName | string | 否    | `MPC-Wallet` | 钱包名称 |




### 3、离开MPC钱包
> leave_mpc_wallet

#### Request

| 字段       | 类型  | 必填 | 示例值  | 描述   |
|----------|-----|----|------|------|
| walletId | int | 是  | `12` | 钱包ID |

#### Response

| 字段         | 类型     | Null | 示例值          | 描述   |
|------------|--------|------|--------------|------|
| walletId   | int    | 否    | `12`         | 钱包ID |
| walletName | string | 否    | `MPC-Wallet` | 钱包名称 |





### 4、查询MPC钱包列表
> get_wallets

#### Response - []

| 字段         | 类型     | Null | 示例值          | 描述                          |
|------------|--------|------|--------------|-----------------------------|
| walletId   | int    | 否    | `12`         | 钱包ID                        |
| walletName | string | 否    | `MPC-Wallet` | 钱包名称                        |
| netType    | int    | 否    | `2`          | 网络类型, 1. Testnet 2. Mainnet |
| status     | string | 否    | `ONLINE`     | 钱包状态 `ONLINE`               |




### 5、获取MPC钱包信息
> get_wallet

#### Request

| 字段       | 类型  | 必填 | 示例值  | 描述   |
|----------|-----|----|------|------|
| walletId | int | 是  | `12` | 钱包ID |


#### Response

| 字段         | 类型     | Null | 示例值          | 描述                          |
|------------|--------|------|--------------|-----------------------------|
| walletId   | int    | 否    | `12`         | 钱包ID                        |
| walletName | string | 否    | `MPC-Wallet` | 钱包名称                        |
| netType    | int    | 否    | `2`          | 网络类型, 1. Testnet 2. Mainnet |
| status     | string | 否    | `ONLINE`     | 钱包状态 `ONLINE`               |






### 6、获取支持链列表
> get_chains

#### Request

| 字段       | 类型  | 必填 | 示例值 | 描述                        |
|----------|-----|----|-----|---------------------------|
| netType  | int | 是  | `2` | 网络类型, 1.Testnet 2.Mainnet |
| nftState | int | 否  | `0` | 是否支持NFT 0.All 1.支持 2.不支持  |


#### Response - []

| 字段              | 类型     | Null | 示例值                                                                        | 描述                        |
|-----------------|--------|------|----------------------------------------------------------------------------|---------------------------|
| currencyId      | int    | 否    | `23`                                                                       | 链ID,也是链的主币ID              |
| netType         | int    | 否    | `2`                                                                        | 网络类型, 1.Testnet 2.Mainnet |
| baseSymbol      | string | 否    | `ETH` `POL` `BNB` `DOT` `ETH(ARB1)`                                        | 主币名称                      |
| abbreviation    | string | 否    | `ETH` `POL` `BSC` `DOT` `ARB1`                                             | 链名名称                      |
| networkFullName | string | 否    | `Ethereum` `Polygon` `Binance Smart Chain` `Polkadot Asset Hub` `Arbitrum` | 链名全称                      |



### 7、搜索支持链列表
> search_chains

#### Request - []

| 字段       | 类型     | 必填 | 示例值                                                | 描述                        |
|----------|--------|----|----------------------------------------------------|---------------------------|
| netType  | int    | 是  | `2`                                                | 网络类型, 1.Testnet 2.Mainnet |
| currency | string | 否  | `ETH` `Ethereum` `MATIC` `POL` `Polygon` `Binance` | 链名称或符号, 最小长度2, 模糊搜索       |


#### Response
* 同 `6、获取支持链列表`







### 8、获取支持协议列表
> get_protocols

#### Request

| 字段       | 类型  | 必填 | 示例值 | 描述                        |
|----------|-----|----|-----|---------------------------|
| netType  | int | 是  | `2` | 网络类型, 1.Testnet 2.Mainnet |
| nftState | int | 否  | `0` | 是否支持NFT 0.All 1.支持 2.不支持  |


#### Response - []

| 字段              | 类型     | Null | 示例值                                                                        | 描述                        |
|-----------------|--------|------|----------------------------------------------------------------------------|---------------------------|
| protocolId      | int    | 否    | `34`                                                                       | 协议ID                      |
| netType         | int    | 否    | `2`                                                                        | 网络类型, 1.Testnet 2.Mainnet |
| currency        | string | 否    | `ERC20`                                                                    | 协议名称                      |
| abbreviation    | string | 否    | `ETH` `POL` `BSC` `DOT` `ARB1`                                             | 链名名称                      |
| networkFullName | string | 否    | `Ethereum` `Polygon` `Binance Smart Chain` `Polkadot Asset Hub` `Arbitrum` | 链名全称                      |
| nftState        | int    | 否    | `1`                                                                        | 是否支持NFT 1.支持 2.不支持        |


### 9、搜索支持协议列表
> search_protocols

#### Request

| 字段       | 类型     | 必填 | 示例值                      | 描述                        |
|----------|--------|----|--------------------------|---------------------------|
| netType  | int    | 是  | `2`                      | 网络类型, 1.Testnet 2.Mainnet |
| currency | string | 否  | `ETH` `Ethereum` `ERC20` | 链名称或协议名称, 最小长度2, 模糊搜索     |


#### Response - []
* 同 `8、获取支持协议列表`







### 10、获取支持币种列表
> get_currencies

#### Request

| 字段       | 类型  | 必填 | 示例值 | 描述                        |
|----------|-----|----|-----|---------------------------|
| netType  | int | 是  | `2` | 网络类型, 1.Testnet 2.Mainnet |

#### Response - []

| 字段               | 类型     | 示例值                                                | 描述                        |
|------------------|--------|----------------------------------------------------|---------------------------|
| currencyId       | int    | `45`                                               | 币种ID                      |
| netType          | int    | `2`                                                | 网络类型, 1.Testnet 2.Mainnet |
| currencyType     | int    | `1` `3`                                            | 币种类型, 1.主币, 3.代币          |
| currency         | string | `ETH` `ERC20`                                      | 主币/代币.主币名称/协议名称           |
| flag             | string | `ETH` `0xdAC17F958D2ee523a2206206994597C13D831ec7` | 主币/代币.主币名称/合约地址           |
| currencyName     | string | `ETH` `USDT`                                       | 币种名称                      |
| currencyFullName | string | `ETH` `Tether USD`                                 | 币种全称                      |
| abbreviation     | string | `ETH`                                              | 链名名称                      |
| networkFullName  | string | `Ethereum`                                         | 链名全称                      |



### 11、搜索支持币种列表
> search_currencies

#### Request

| 字段           | 类型     | 必填 | 示例值              | 描述                        |
|--------------|--------|----|------------------|---------------------------|
| netType      | int    | 是  | `2`              | 网络类型, 1.Testnet 2.Mainnet |
| currency     | string | 否  | `ETH` `Ethereum` | 二选一, 链名称或符号, 最小长度2        |
| currencyName | string | 是  | `ETH` `USDT`     | 二选一, 币种名称, 最小长度2          |
| flag         | string | 否  | `0xdAC17F`       | 代币合约地址, 最小长度6             |

#### Response - []
* 同 `10、获取支持币种列表`



### 12、添加代币币种
> add_currency

#### Request

| 字段         | 类型     | 必填 | 示例值                                          | 描述                                     |
|------------|--------|----|----------------------------------------------|----------------------------------------|
| protocolId | int    | 是  | `34`                                         | 协议ID, 参考get_protocols或search_protocols |
| flag       | string | 是  | `0xdAC17F958D2ee523a2206206994597C13D831ec7` | 代币合约地址                                 |


#### Response
* 同 `10、获取支持币种列表`








### 13、获取NFT项目列表
> get_nft_projects

#### Request

| 字段       | 类型  | 必填 | 示例值 | 描述                        |
|----------|-----|----|-----|---------------------------|
| netType  | int | 是  | `2` | 网络类型, 1.Testnet 2.Mainnet |

#### Response - []

| 字段               | 类型     | 示例值                                                | 描述                        |
|------------------|--------|----------------------------------------------------|---------------------------|
| currencyId       | int    | `45`                                               | 币种ID                      |
| netType          | int    | `2`                                                | 网络类型, 1.Testnet 2.Mainnet |
| currency         | string | `ETH` `ERC20`                                      | 主币/代币.主币名称/协议名称           |
| flag             | string | `ETH` `0xdAC17F958D2ee523a2206206994597C13D831ec7` | 主币/代币.主币名称/合约地址           |
| abbreviation     | string | `ETH`                                              | 链名名称                      |
| networkFullName  | string | `Ethereum`                                         | 链名全称                      |
| nftState         | int    | `2`                                                | 1.NFT项目 2.普通币种            |
| projectName      | string | `Blokyz`                                           | NFT项目名称                   |
| totalSupply      | string | `9996`                                             | NFT总供应量                   |



### 14、搜索NFT项目列表
> search_nft_projects

#### Request

| 字段          | 类型     | 必填 | 示例值              | 描述                        |
|-------------|--------|----|------------------|---------------------------|
| netType     | int    | 是  | `2`              | 网络类型, 1.Testnet 2.Mainnet |
| currency    | string | 否  | `ETH` `Ethereum` | 二选一, 链名称或符号, 最小长度2        |
| projectName | string | 是  | `Blokyz`         | 二选一, NFT项目名称, 最小长度2       |
| flag        | string | 否  | `0xdAC17F`       | NFT合约地址, 最小长度6            |

#### Response - []
* 同 `13、获取NFT项目列表`



### 15、添加NFT项目
> add_nft_project

#### Request

| 字段         | 类型     | 必填 | 示例值                                          | 描述                                     |
|------------|--------|----|----------------------------------------------|----------------------------------------|
| protocolId | int    | 是  | `34`                                         | 协议ID, 参考get_protocols或search_protocols |
| flag       | string | 是  | `0x84270A00a77D45ae007D2b0897F05b872ad1704F` | 合约地址或代币ID                              |

#### Response
* 同 `13、获取NFT项目列表`









### 16、获取钱包地址列表
> get_addresses

#### Request

| 字段         | 类型  | 必填 | 示例值  | 描述                  |
|------------|-----|----|------|---------------------|
| walletId   | int | 是  | `12` | 钱包ID                |
| chainId    | int | 否  | `23` | 可选, 按链ID过滤          |
| currencyId | int | 否  | `45` | 可选, 按币种ID过滤         |
| pageIndex  | int | 否  | `1`  | 可选, 页码, 默认1; 需与 pageSize 成对传  |
| pageSize   | int | 否  | `20` | 可选, 每页条数，默认20，最大100; 需与 pageIndex 成对传 |

#### Response - []

| 字段               | 类型     | Null | 示例值                                                | 描述                          |
|------------------|--------|------|----------------------------------------------------|-----------------------------|
| addressId        | int    | 否    | `102`                                              | 地址ID                        |
| walletId         | int    | 否    | `12`                                               | 钱包名称                        |
| currencyId       | int    | 否    | `45`                                               | 钱包名称                        |
| addressStr       | String | 否    | `0x7412f0ef024d6be473703c677e502ba1f7c18e2c`       | 钱包地址, 或EOS和VAULTA链账户        |
| addressPath      | String | 否    | `m/44'/60'/0'/0/0`                                 | 钱包路径                        |
| netType          | int    | 否    | `2`                                                | 网络类型, 1. Testnet 2. Mainnet |
| currencyType     | int    | 否    | `1` `3`                                            | 币种类型, 1.主币, 3.代币            |
| currency         | string | 否    | `ETH` `ERC20`                                      | 主币/代币.主币名称/协议名称             |
| flag             | string | 否    | `ETH` `0xdAC17F958D2ee523a2206206994597C13D831ec7` | 主币/代币.主币名称/合约地址             |
| currencyName     | string | 否    | `ETH` `USDT`                                       | 币种名称                        |
| currencyFullName | string | 否    | `ETH` `Tether USD`                                 | 币种全称                        |
| abbreviation     | string | 否    | `ETH`                                              | 链名名称                        |
| networkFullName  | string | 否    | `Ethereum`                                         | 链名全称                        |



### 17、搜索地址列表
> search_addresses

#### Request

| 字段           | 类型     | 必填 | 示例值      | 描述                                        |
|--------------|--------|----|----------|-------------------------------------------|
| addressStr   | string | 是  | `c18e2c` | 钱包地址或EOS/VAULTA账户, 最小长度6, 模糊搜索            |
| currencyId   | int    | 否  | `45`     | 可选, 按币种ID过滤                               |
| currencyType | int    | 否  | `1` `3`  | 可选, 按币种类型过滤, 0.全部 1.主币 3.代币, enum=0\|1\|3 |

#### Response - []
* 同 `16、获取钱包地址列表`




### 18、添加钱包地址
> add_address

#### Request

| 字段         | 类型  | 必填 | 示例值  | 描述                                          |
|------------|-----|----|------|---------------------------------------------|
| walletId   | int | 是  | `12` | 钱包ID, 参考get_wallets                         |
| currencyId | int | 否  | `45` | 币种ID, 参考search_currencies或search_currencies |

#### Response

| 字段      | 类型     | Null | 示例值 | 描述    |
|---------|--------|------|-----|-------|
| success | int    | 否    | `0` | 成功数量  |
| existed | int    | 否    | `0` | 已存在数量 |
| failed  | int    | 否    | `0` | 失败数量  |
| pending | String | 否    | `1` | 待审批数量 |









### 19、获取地址余额
> get_address_balance

#### Request

| 字段        | 类型  | 必填 | 示例值   | 描述                    |
|-----------|-----|----|-------|-----------------------|
| addressId | int | 是  | `102` | 地址ID, 参考get_addresses |

#### Response

| 字段           | 类型     | Null | 示例值                                          | 描述                          |
|--------------|--------|------|----------------------------------------------|-----------------------------|
| netType      | int    | 否    | `2`                                          | 网络类型, 1. Testnet 2. Mainnet |
| addressId    | int    | 是    | `102`                                        | 地址ID                        |
| addressStr   | int    | 是    | `0x7412f0ef024d6be473703c677e502ba1f7c18e2c` | 地址字符串                       |
| currencyType | int    | 否    | `1` `3`                                      | 币种类型, 1.主币, 3.代币            |
| currency     | string | 否    | `ETH` `ERC20`                                | 主币/代币.主币名称/协议名称             |
| currencyName | string | 否    | `ETH` `USDT`                                 | 币种名称                        |
| balance      | string | 否    | `1.435`                                      | 余额                          |


### 20、查询地址余额
> query_address_balance

#### Request

| 字段         | 类型     | 必填 | 示例值                                          | 描述                        |
|------------|--------|----|----------------------------------------------|---------------------------|
| addressStr | string | 是  | `0x7412f0ef024d6be473703c677e502ba1f7c18e2c` | 区块链地址字符串, 或EOS/VAULTA账户   |
| currencyId | int    | 否  | `45`                                         | 币种ID, 参考search_currencies |


#### Response

| 字段           | 类型     | Null | 示例값                                          | 描述                          |
|--------------|--------|------|----------------------------------------------|-----------------------------|
| netType      | int    | 否    | `2`                                          | 网络类型, 1. Testnet 2. Mainnet |
| addressId    | int    | 是    | `102`                                        | 地址ID, 如果地址未添加则值为0           |
| addressStr   | int    | 是    | `0x7412f0ef024d6be473703c677e502ba1f7c18e2c` | 地址字符串                       |
| currencyType | int    | 否    | `1` `3`                                      | 币种类型, 1.主币, 3.代币            |
| currency     | string | 否    | `ETH` `ERC20`                                | 主币/代币.主币名称/协议名称             |
| currencyName | string | 否    | `ETH` `USDT`                                 | 币种名称                        |
| balance      | string | 否    | `1.435`                                      | 余额                          |






### 21、发送普通交易
> send_transaction

#### Request

| 字段        | 类型     | 必填 | 示例值                                          | 描述                                                         |
|-----------|--------|----|----------------------------------------------|------------------------------------------------------------|
| addressId | int    | 是  | `102`                                        | 发送地址ID                                                     |
| toAddress | string | 是  | `0x7412f0ef024d6be473703c677e502ba1f7c18e2c` | 收币地址                                                       |
| amount    | string | 是  | `0.01`                                       | 发送数量                                                       |
| memo      | string | 否  | `123456`                                     | [xrp, eos, trx, trc20, sol, spl, algo, atom]有Memo、[xrp]需数字 |
| evmNonce  | *int   | 否  | `null`, `0`                                  | 默认null, EVM链nonce, 用于替换待处理交易                               |
| comment   | string | 是  | `send test`                                  | 交易说明                                                       |



#### Response

| 字段            | 类型     | Null | 示例值                                                                  | 描述                             |
|---------------|--------|------|----------------------------------------------------------------------|--------------------------------|
| netType       | int    | 否    | `2`                                                                  | 网络类型, 1. Testnet 2. Mainnet    |
| bundleId      | string | 否    | `1967806516108304386`                                                | 交易ID                           |
| status        | string | 否    | `PENDING_APPROVAL`                                                   | 交易状态                           |
| txHash        | string | 否    | `0x73562577af5d7b8b5fd86a4686acf4998d7a6689a7477c34d1b4dc40859b2a41` | 交易Hash，仅审批通过后有值                |
| amount        | string | 否    | `0.01`                                                               | 发送数量, 仅普通转币                    |
| toAddress     | string | 否    | `1967806516108304386`                                                | 收币地址                           |
| creatorName   | string | 否    | `tait`                                                               | 发起交易者                          |
| fromBundleId  | string | 否    | `1967806516108304385`                                                | 被加速的交易ID,如果有表示当前是加速记录          |
| retryBundleId | string | 否    | `1967806516108304387`                                                | 重试交易ID，如果有表示当前记录被重试发起新交易       |
| currencyType  | int    | 否    | `1` `3`                                                              | 币种类型, 1.主币, 3.代币               |
| currency      | string | 否    | `ETH` `ERC20`                                                        | 主币/代币.主币名称/协议名称                |
| flag          | string | 否    | `ETH` `0xdAC17F958D2ee523a2206206994597C13D831ec7`                   | 主币/代币.主币名称/合约地址                |
| currencyName  | string | 否    | `ETH` `USDT`                                                         | 币种名称                           |
| ProjectName   | string | 否    | `JJet`                                                               | NFT项目名称, 仅NFT交易                |
| TokenId       | string | 否    | `1`                                                                  | NFT Token ID, 仅NFT交易           |
| TokenAmount   | string | 否    | `10`                                                                 | NFT Token 发送数量, 仅ERC1155-NFT交易 |
| signText      | string | 是    | `{"types":...}`                                                      | 待签名内容, 仅 DApp 签名类交易有值（TEE_CRYPTO_TRANSACTION_SIGN）, `send_contract_sign` 返回实际内容 |



### 22、发送NFT交易
> send_nft_transaction

#### Request

| 字段          | 类型     | 必填 | 示例值                                          | 描述                        |
|-------------|--------|----|----------------------------------------------|---------------------------|
| addressId   | int    | 是  | `102`                                        | 发送地址ID                    |
| projectId   | int    | 是  | `56`                                         | NFT项目ID                   |
| toAddress   | string | 是  | `0x7412f0ef024d6be473703c677e502ba1f7c18e2c` | 收币地址                      |
| tokenId     | string | 是  | `2`                                          | NFT Token ID              |
| tokenAmount | string | 否  | `20`                                         | NFT Token数量, 仅ERC1155协议需要 |
| comment     | string | 是  | `test send`                                  | 交易说明                      |

#### Response
* 同 `21、发送普通交易`





### 23、发送合约交易
> send_contract_transaction

#### Request

| 字段        | 类型     | 必填 | 示例值                                          | 描述                                       |
|-----------|--------|----|----------------------------------------------|------------------------------------------|
| addressId | int    | 是  | `102`                                        | 发送地址ID, 参考get_addresses或search_addresses |
| toAddress | string | 否  | `0x7412f0ef024d6be473703c677e502ba1f7c18e2c` | 接收方地址（合约或普通账户）, 填写时按发送地址所属链格式校验          |
| data      | string | 是  | `0xa9059cbb000000...`                        | 调用数据（calldata）, 0x开头的十六进制字符串             |
| amount    | string | 否  | `0.01`                                       | 随交易一起发送的原生币数量, 单位：ETH（非wei）              |
| comment   | string | 是  | `call contract`                              | 交易说明                                     |

#### Response
* 同 `21、发送普通交易`





### 24、发送合约签名
> send_contract_sign

发起 DApp/合约消息的链下签名，`signType` 选择签名方式（`1` signPersonalMessage / `2` signTypedData）。仅创建 `PENDING_APPROVAL` 待审批的签名请求，需经 `approval_transaction` 审批；本身不上链、不消耗 Gas，非幂等，重复调用会产生多笔独立的签名请求。

#### Request

| 字段        | 类型     | 必填 | 示例值                     | 描述                                                          |
|-----------|--------|----|-------------------------|-------------------------------------------------------------|
| addressId | int    | 是  | `102`                   | 签名地址ID, 参考get_addresses或search_addresses              |
| signType  | int    | 是  | `1`                     | 签名类型, 1.signPersonalMessage 2.signTypedData, enum=1\|2           |
| signText  | string | 是  | `hello` 或 EIP-712 JSON | 待签名内容, signTypedData 时传 EIP-712 typed data 的 JSON 字符串        |

#### Response
* 同 `21、发送普通交易`





### 25、获取交易列表
> get_transactions

#### Request

| 字段        | 类型     | 必填 | 示例值                                                                                     | 描述                                                                              |
|-----------|--------|----|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| walletId  | int    | 是  | `12`                                                                                    | 钱包ID                                                                            |
| addressId | int    | 否  | `102`                                                                                   | 可选, 按地址ID过滤                                                                     |
| txType    | string | 否  | `TEE_CRYPTO_TRANSACTION` `TEE_CONTRACT_TRANSACTION_NFT` `TEE_CONTRACT_TRANSACTION_DAPP` | 可选, 按交易类型过滤                                                                     |
| status    | string | 否  | `PENDING_APPROVAL` `TIMEOUT` `APPROVED` `REJECTED` `ERROR` `REVOKED`                    | 可选, 按交易状态过滤, enum=PENDING_APPROVAL\|TIMEOUT\|APPROVED\|REJECTED\|ERROR\|REVOKED |
| pageIndex | int    | 否  | `1`                                                                                     | 可选, 页码, 默认1, 需与 pageSize 成对传                                                  |
| pageSize  | int    | 否  | `20`                                                                                    | 可选, 每页条数, 默认20, 最大100, 需与 pageIndex 成对传                                     |

#### Response - []

```text
{
   "transaction": transaction, // Transaction info
   "accelerates": accelerates  // Transaction accelerate data
}
```

交易信息: transaction
* 同 `21、发送普通交易`

加速记录: accelerates - []

| 字段       | 类型     | Null | 示例值                   | 描述   |
|----------|--------|------|-----------------------|------|
| bundleId | string | 否    | `1967806516108304386` | 交易ID |
| status   | string | 是    | `PENDING_APPROVAL`    | 交易状态 |



### 26、获取交易信息
> get_transaction

#### Request

| 字段       | 类型     | 必填 | 示例值                   | 描述   |
|----------|--------|----|-----------------------|------|
| bundleId | string | 是  | `1967806516108304386` | 交易ID |

#### Response

```text
{
   "transaction": transaction, // Transaction info
   "accelerates": accelerates  // Transaction accelerate data
}
```



### 27、审批交易
> approval_transaction

#### Request

| 字段         | 类型     | 必填 | 示例值                   | 描述               |
|------------|--------|----|-----------------------|------------------|
| bundleId   | string | 是  | `1967806516108304386` | 待审批交易ID（仅交易类 bundleId；`add_address` 产生的地址派生审批单不在此列，需 App 端处理） |
| isApproved | bool   | 是  | `true`                | true.同意 false.拒绝 |
| comment    | string | 是  | `agent approved`      | 审批备注             |

#### Response

```text
{
   "transaction": transaction, // Transaction info
   "accelerates": accelerates  // Transaction accelerate data
}
```


### 28、自定义地址路径开关
> custom_address_path

切换本地 HD 钱包「自定义派生路径」开关，仅更新本地设置，不会派生或添加任何地址。开启后，后续通过 `add_address` 添加的地址将自动递增地址index。

#### Request

| 字段     | 类型   | 必填 | 示例值    | 描述                             |
|--------|------|----|--------|--------------------------------|
| enable | bool | 是  | `true` | true.开启自定义地址路径 false.关闭自定义地址路径 |


#### Response

| 字段     | 类型   | 必填 | 示例值    | 描述              |
|--------|------|----|--------|-----------------|
| enable | bool | 否  | `true` | 更新后的自定义地址路径开关状态 |



### 29、查询地址派生审批请求
> get_gen_address_requests

查询 `add_address` 发起的地址派生审批请求及其最新状态，调用时会先向 MPC 服务同步一次状态再查本地记录。适用于 `add_address` 返回 `resultStatus=4`（待审批）后轮询审批结果，只读且幂等。

派生审批单需在 **App 端**审批：`approval_transaction` 只接受交易类 bundleId，传入派生审批单会回 `[t_transaction_tee] record not found`（MCP 当前未提供派生单的撤销/驳回入口，不处理则等待服务端超时）。

#### Request

| 字段        | 类型     | 必填 | 示例值                | 描述                                                                                     |
|-----------|--------|----|--------------------|----------------------------------------------------------------------------------------|
| walletId  | int    | 是  | `12`               | 钱包ID, 参考get_wallets                                                                   |
| status    | string | 否  | `PENDING_APPROVAL` | 可选, 按审批状态过滤, enum=PENDING_APPROVAL\|TIMEOUT\|APPROVED\|REJECTED\|ERROR\|REVOKED |
| pageIndex | int    | 否  | `1`                | 可选, 页码, 默认1, 需与 pageSize 成对传                                                |
| pageSize  | int    | 否  | `20`               | 可选, 每页条数，默认20，最大100, 需与 pageIndex 成对传                                       |

#### Response - []

| 字段          | 类型     | Null | 示例值                    | 描述                                                          |
|-------------|--------|------|------------------------|---------------------------------------------------------------|
| tgaId       | int    | 否    | `1`                    | 请求ID                                                        |
| walletId    | int    | 否    | `1`                    | 钱包ID                                                        |
| bundleId    | string | 否    | `2132776412295409664`  | 审批单ID（用于 App 端定位该笔派生审批，不可传给 approval_transaction）        |
| status      | string | 否    | `PENDING_APPROVAL`     | 审批状态, PENDING_APPROVAL / TIMEOUT / APPROVED / REJECTED / ERROR / REVOKED |
| requestType | string | 否    | （可为空串）             | 请求类型，服务端原值透传（实测 test 环境返回空串）                              |
| createTime  | string | 否    | `1797328496434`          | 创建时间, Unix 毫秒时间戳字符串                                    |
| expireAfter | int    | 否    | `894372`                 | 距审批请求过期的**剩余毫秒**（服务端倒计时，每次同步刷新，终态时为 `0`；实测标准窗口 900 秒 = 初始 900000） |
