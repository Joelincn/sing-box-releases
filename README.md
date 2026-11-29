# 🐎 sing-box Mustang

基于 [reF1nd/sing-box](https://github.com/reF1nd/sing-box) 的自定义构建，支持 DNS 轮询策略。

（上游文档： https://github.com/reF1nd/sing-box/tree/reF1nd-testing-next/docs/configuration ）

## 特性

- **DNS 轮询策略**：支持在 DNS 组中使用 `round_robin` 策略，另有组内服务商 15 分钟熔断剔除（`exclude_threshold`）
- **出站负载均衡熔断**：`loadbalance` 组 15 分钟熔断剔除（`exclude_threshold`），三种策略通用
- **支持Mieru 协议出站**
- **支持Sudoku 协议出站**
- **多平台支持**：Windows amd64、Linux arm64/amd64、Android SFA

## 支持的平台

| 平台 | 架构 | 输出文件 |
|------|------|----------|
| Windows | amd64 | `sing-box-{version}-windows-amd64.zip`  |  
| Linux | arm64/amd64 | `sing-box-{version}-linux-arm64.tar.gz`/`sing-box-{version}-linux-amd64.tar.gz` |
| Android | arm64-v8a | `SFA-{version}-arm64-v8a.apk`、`SFA-{version}-universal.apk` |

( Windows和Linux建议配合Gui For Singbox使用，Gui For Singbox项目地址 ：https://github.com/GUI-for-Cores/GUI.for.SingBox )

## DNS 轮询策略

本构建包含 DNS 轮询组策略功能：

```json
{
  "dns": {
    "servers": [
      {
        "type": "group",
        "tag": "dns-group",
        "strategy": "round_robin",
        "servers": ["dns-a", "dns-b", "dns-c"],
        "exclude_threshold": 10
      }
    ]
  }
}
```

**两种策略可用**：
- `concurrent`（默认）：并发查询所有服务器，返回最快响应
- `round_robin`：按轮询顺序只查一台服务器（无 fallback），N 个并发均摊到 N 台，适合有配额限制的服务商

**组内熔断剔除**（`exclude_threshold`，两种策略通用）：
- 组内某服务商 15 分钟窗口内失败满 N 次即剔除，不再参与查询
- 每 15 分钟窗口轮转，计数与剔除自动清零恢复
- 全被剔除时 fail-open：仍用全量列表，保证不断服
- 不填或填 0 即关闭（默认关闭）

## 出站负载均衡熔断剔除

`loadbalance` 出站新增 `exclude_threshold`（与 DNS 组熔断同系列）：

```json
{
  "outbounds": [
    {
      "type": "loadbalance",
      "tag": "lb-out",
      "outbounds": ["proxy-a", "proxy-b", "proxy-c"],
      "strategy": "round-robin",
      "exclude_threshold": 3
    }
  ]
}
```

- 三种策略通用：`round-robin`、`consistent-hashing`、`sticky-sessions`
  （基础用法看: https://github.com/reF1nd/sing-box/blob/reF1nd-testing-next/docs/configuration/outbound/loadbalance.zh.md )
- 某节点 15 分钟窗口内真实拨号失败满 N 次即暂时剔除，窗口轮转自动恢复
- 只计真实业务失败：调用方主动取消不计，URL 测试失败只影响可用性判定、不计入
- 不填或填 0 即关闭（默认关闭）

**剔除联动掐线**（`interrupt_exist_connections`＋`interrupt_exclude`）：
- 节点被熔断剔除时，可选同时掐断它的已有连接（默认只跳过新连接）
- `interrupt_exclude` 豁免命中连接不断开：条目内多条件 AND、条目间 OR，条件含 `domain_suffix` / `package_name`（仅 Android）/ `process_name` / `process_path`（仅桌面）/ `port` / `rule_set`
- 注意：条目至少写一个条件（空条目会被解析器静默丢弃）；`rule_set` 写错 tag 启动报错；豁免只保不断开，被剔节点照样不接新连；域名条件要求域名可见

典型配置：

```json
{
  "outbounds": [
    {
      "type": "loadbalance",
      "tag": "lb-out",
      "outbounds": ["proxy-a", "proxy-b", "proxy-c"],
      "strategy": "round-robin",
      "exclude_threshold": 5,
      "interrupt_exist_connections": true,
      "interrupt_exclude": [
        {
          "domain_suffix": ["bank.com"],
          "package_name": ["com.example.bank"]
        },
        {
          "port": [22]
        }
      ]
    }
  ]
}
```

说明：银行类 App 不掐线、SSH 22 端口不掐线；条目内条件 AND、条目间 OR；`package_name` 仅 Android，`process_name`/`process_path` 仅桌面

## Mieru 出站

支持 `mieru` 协议出站（用户名/密码认证，多路复用与流量伪装可配）：

```json
{
  "outbounds": [
    {
      "type": "mieru",
      "tag": "mieru-out",
      "server": "example.com",
      "server_port": 443,
      "username": "user",
      "password": "pass",
      "transport": "tcp",
      "multiplexing": "multiplex"
    }
  ]
}
```

## Sudoku 出站

支持 `sudoku` 协议出站（密钥认证，可选 AEAD 加密、填充、自定义码表、HTTP 伪装）：

```json
{
  "outbounds": [
    {
      "type": "sudoku",
      "tag": "sudoku-out",
      "server": "example.com",
      "server_port": 443,
      "key": "your-secret-key",
      "aead": "aes-128-gcm",
      "padding_min": 100,
      "padding_max": 1500,
      "http_mask_mode": "auto"
    }
  ]
}
```

## 版本号说明

版本号格式：`{主版本}-Mustang.{修订号}`

- **主版本**：跟随 reF1nd/sing-box 的版本号（如 `1.14.0`）
- **Mustang**：Mustang Build 标识
- **修订号**：自定义构建的修订版本

示例：`1.14.0-Mustang.1`


## 相关仓库

- [Joelincn/sing-box](https://github.com/Joelincn/sing-box) - 包含 DNS 轮询策略的 fork
- [reF1nd/sing-box](https://github.com/reF1nd/sing-box) - 上游仓库

## 许可证

参见 [LICENSE](LICENSE) 文件。
