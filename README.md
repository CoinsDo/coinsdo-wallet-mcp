# coinsdo-wallet-mcp

## MCP服务
> 基于 [mcp-go](https://github.com/mark3labs/mcp-go) 开发，服务名称 `coinsdo-wallet-mcp`。

> ##### 数据路径 
> macOS/darwin: `/Users/用户名/Library/Application Support/coinsdo-wallet-mcp/`
> 
> linux: `/home/用户名/.config/coinsdo-wallet-mcp/`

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
      "version": "V1.0.0"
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
          "destructiveHint": true,
          "idempotentHint": false,
          "openWorldHint": true
        },
        "description": "User login or sign in",
        "inputSchema": {
          "type": "object",
          "properties": {
            "userPassword": {
              "type": "string",
              "description": "Required, User password"
            }
          },
          "required": [
            "userPassword"
          ],
          "additionalProperties": false
        },
        "name": "user_login",
        "outputSchema": {
          "additionalProperties": false,
          "properties": {
            "ServerName": {
              "description": "MCP service name",
              "type": "string"
            },
            "ServerVersion": {
              "description": "MCP service version",
              "type": "string"
            },
            "dbVersion": {
              "description": "Database version",
              "type": "string"
            }
          },
          "required": [
            "ServerName",
            "ServerVersion",
            "dbVersion"
          ],
          "type": "object"
        }
      },
      {},
      {},
      {}
    ]
  }
}
```


## Tool 工具

* Header 请求头需携带 Session ID
* 仅 status 不需登录可访问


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
| ServerVersion   | string | 否    | `V1.0.0`                                                          | MPC钱包服务版本                         |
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
        "text": "{\"transportType\":\"http\",\"environmentName\":\"test\",\"ServerName\":\"coinsdo-wallet-mcp\",\"ServerVersion\":\"V1.0.0\",\"dbVersion\":\"2.0.30+1424\",\"latestDbVersion\":\"2.0.30+1424\",\"mainBaseUrl\":\"https://merchant.coinsdo.com/coinsdo/wallet\",\"testBaseUrl\":\"https://merchant.coinsdotest.com/coinsdo/wallet\",\"teeBaseUrl\":\"https://merchant.coinsdotest.com/coinsdo/tee\"}"
      }
    ],
    "structuredContent": {
      "transportType": "http",
      "environmentName": "test",
      "ServerName": "coinsdo-wallet-mcp",
      "ServerVersion": "V1.0.0",
      "dbVersion": "2.0.30+1424",
      "latestDbVersion": "2.0.30+1424",
      "mainBaseUrl": "https://merchant.coinsdo.com/coinsdo/wallet",
      "testBaseUrl": "https://merchant.coinsdotest.com/coinsdo/wallet",
      "teeBaseUrl": "https://merchant.coinsdotest.com/coinsdo/tee",
      "clientName": "curl-client",
      "clientVersion": "1.0.0"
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
>leave_mpc_wallet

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
> get_nft_project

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
> search_nft_project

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
| pageIndex  | int | 否  | `1`  | 可选, 页码, 默认1         |
| pageSize   | int | 否  | `20` | 可选, 每页条数，默认20，最大100 |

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





### 24、获取交易列表
> get_transactions

#### Request

| 字段        | 类型     | 必填 | 示例值                                                                                     | 描述                                                                              |
|-----------|--------|----|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| walletId  | int    | 是  | `12`                                                                                    | 钱包ID                                                                            |
| addressId | int    | 否  | `102`                                                                                   | 可选, 按地址ID过滤                                                                     |
| txType    | string | 否  | `TEE_CRYPTO_TRANSACTION` `TEE_CONTRACT_TRANSACTION_NFT` `TEE_CONTRACT_TRANSACTION_DAPP` | 可选, 按交易类型过滤                                                                     |
| status    | string | 否  | `PENDING_APPROVAL` `TIMEOUT` `APPROVED` `REJECTED` `ERROR` `REVOKED`                    | 可选, 按交易状态过滤, enum=PENDING_APPROVAL\|TIMEOUT\|APPROVED\|REJECTED\|ERROR\|REVOKED |
| pageIndex | int    | 否  | `1`                                                                                     | 可选, 页码, 默认1                                                                     |
| pageSize  | int    | 否  | `20`                                                                                    | 可选, 每页条数, 默认20, 最大100                                                           |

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



### 25、获取交易信息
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



### 26、审批交易
> approval_transaction

#### Request

| 字段         | 类型     | 必填 | 示例值                   | 描述               |
|------------|--------|----|-----------------------|------------------|
| bundleId   | string | 是  | `1967806516108304386` | 待审批交易ID          |
| isApproved | bool   | 是  | `true`                | true.同意 false.拒绝 |
| comment    | string | 是  | `agent approved`      | 审批备注             |

#### Response

```text
{
   "transaction": transaction, // Transaction info
   "accelerates": accelerates  // Transaction accelerate data
}
```


### 27、自定义地址路径开关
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
