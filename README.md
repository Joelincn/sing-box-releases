# 🐎 sing-box Mustang

基于 [reF1nd/sing-box](https://github.com/reF1nd/sing-box) 的自定义构建，支持 DNS 轮询策略。

（上游文档： https://ref1nd.github.io/sing-box-docs/zh-Hans/docs/ ）

## 特性

- **DNS 轮询策略**：支持在 DNS 组中使用 `round_robin` 策略，另有组内服务商 15 分钟熔断剔除（`exclude_threshold`）
- **自动 ECS 与 DNS 策略同步**：`dns.auto_client_subnet` 自动探测出口地址下发 ECS 并按 IPv4/IPv6 能力调整 DNS 策略
- **出站负载均衡熔断**：`loadbalance` 组 15 分钟熔断剔除（`exclude_threshold`），三种策略通用
- **被动 TCP 吞吐质量筛选**：`loadbalance` / `urltest` 可选 `quality`，短连接结束时读取内核 `TCP_INFO`，长连接/多路复用连接低频周期读取字节增量，无逐包计数、无主动探测、不破坏 splice
- **支持Mieru 协议出站**
- **支持Sudoku 协议出站**
- **线路优化**：透明连接重试（`connect_retry`）＋入口服务器自动故障转移（`entry_failover`）
- **多平台支持**：Windows amd64、Linux arm64/amd64、Android SFA（arm64-v8a/x86_64/x86/armeabi-v7a）

## 支持的平台

| 平台 | 架构 | 输出文件 |
|------|------|----------|
| Windows | amd64 | `sing-box-{version}-windows-amd64.zip`  |  
| Linux | arm64/amd64 | `sing-box-{version}-linux-arm64.tar.gz`/`sing-box-{version}-linux-amd64.tar.gz` |
| Android | arm64-v8a / x86_64 / x86 / armeabi-v7a | `SFA-{version}-{abi}.apk`、`SFA-{version}-universal.apk`，另提供 `SFA-{version}-legacy-android-5-*.apk` |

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

## 自动 ECS 与 DNS 策略同步

`dns.auto_client_subnet` 在启动时和每 60 分钟自动探测本机出口公网地址，把它的掩码前缀作为所有 DNS 查询的默认 EDNS Client Subnet（ECS）；同时根据探测到的 IPv4/IPv6 能力自动设置默认 DNS 策略，让 CDN 调度和地址族选择更贴合实际出口。

**最简写法**（只开开关，其余用默认值）：

```json
{
  "dns": {
    "auto_client_subnet": {
      "enabled": true
    }
  }
}
```

**完整写法**（下面每一项都是默认值，不修改可整行省略）：

```json
{
  "dns": {
    "auto_client_subnet": {
      "enabled": true,
      "ipv4_prefix": 24,
      "ipv6_prefix": 56,
      "refresh_interval": "60m",
      "startup_wait": "3s",
      "timeout": "3s",
      "sync_dns_strategy": true,
      "use_interface_fallback": true,
      "providers": [
        "https://myip.ipip.net",
        "https://ip.sb",
        "https://ifconfig.me/ip",
        "https://icanhazip.com",
        "https://ipinfo.io/ip",
        "https://api.ipify.org"
      ],
      "stun_servers": [
        "stun.chat.bilibili.com:3478",
        "stun.cloudflare.com:3478",
        "stun.l.google.com:19302"
      ],
      "bootstrap_dns": [
        "223.5.5.5:53",
        "119.29.29.29:53",
        "114.114.114.114:53",
        "1.1.1.1:53",
        "8.8.8.8:53"
      ]
    }
  }
}
```

> 上例中的数值、布尔值、列表全部是程序内置默认值，**不改就不必写**；只写 `"enabled": true` 与完整写法效果相同。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `enabled` | `false` | 总开关，必须显式设为 `true` 才启用 |
| `ipv4_prefix` | `24` | IPv4 ECS 前缀长度（1–32），越短越保护隐私、越粗 |
| `ipv6_prefix` | `56` | IPv6 ECS 前缀长度（1–128） |
| `refresh_interval` | `"60m"` | 多久重新探测一次出口地址 |
| `startup_wait` | `"3s"` | 启动时最多等多久拿探测结果；超时先启动，后台继续探测并生效 |
| `timeout` | `"3s"` | 单次探测请求超时（失败后内部自动重试） |
| `sync_dns_strategy` | `true` | 按探测结果自动设置默认 DNS 策略；设为 `false` 则只下发 ECS 不改策略 |
| `use_interface_fallback` | `true` | 探测全部失败时，退回用本机网卡地址推算出口前缀 |
| `providers` | 内置 6 个查 IP 的 HTTPS 接口 | 依次尝试的出口 IP 查询服务；国内不可达可换成自己能访问的 |
| `stun_servers` | 内置 3 个 STUN 服务器 | STUN 方式探测出口地址，与 `providers` 互为补充 |
| `bootstrap_dns` | 内置 5 个公共 DNS | 解析 `providers` / `stun_servers` 域名时使用，避免循环依赖 |

要点：

- 与 `client_subnet` **互斥**，两者同时配置会启动报错；手动指定 `client_subnet` 时请关闭本功能。
- 自动忽略私网/保留段（`100.64.0.0/10`、`198.18.0.0/15`、`fc00::/7` 等），不会把 Fake-IP 或内网地址当成出口。
- 策略同步规则：同时有 IPv4+IPv6 → `prefer_ipv6`；仅 IPv4 → `ipv4_only`；仅 IPv6 → `ipv6_only`。
- 探测请求需要能绕过隧道直连，否则可能测到隧道出口的地址。日志出现 `auto client subnet: ... bypass ...` 告警时，按提示配置 `route.auto_detect_interface`、`route.default_mark` 或 `tun.auto_redirect_output_mark` 之一。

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
- `interrupt_exclude` 豁免命中连接不断开：条目内多条件 AND、条目间 OR，条件含 `domain_suffix` / `package_name`（仅 Android）/ `process_name` / `process_path`（仅桌面）/ `port` / `rule_set`；同样适用于 `loadbalance` 的 `quality` 降级断线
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

## 被动 TCP 吞吐质量筛选（`quality`）

`loadbalance` 和 `urltest` 组可启用被动质量筛选：短连接结束时读取一次内核 `TCP_INFO` 的收发字节数与最后数据活动时间；长连接/多路复用连接（如 Mieru underlay、HTTP Mask 连接复用等）由通用周期采样器每 10 秒读取一次字节增量，达到阈值即生成样本。不逐包计数、不主动探测、不增加额外流量，并保留原有 splice 快速路径。

**作用与适用场景**：传统 `urltest` 只测延迟，节点被限速/阻断时可能仍显示“低延迟”但实际下载、视频、网页加载很慢。`quality` 用真实 TCP 流量的吞吐（goodput）做被动筛选，把“延迟看起来低但吞吐已经劣化”的叶子节点标为 `degraded`，让 `loadbalance` / `urltest` 优先避开它们，同时不产生额外探测流量。适合节点容易限速、晚高峰拥挤或长连接复用较多的环境；刚启动样本不足时不会误杀节点。

```json
{
  "outbounds": [
    {
      "type": "loadbalance",
      "tag": "lb-out",
      "outbounds": ["proxy-a", "proxy-b", "proxy-c"],
      "strategy": "round-robin",
      "quality": {
        "enabled": true,
        "min_goodput_mbps": 7,
        "relative_floor": 0.35,
        "window": "30m",
        "min_samples": 3,
        "min_sample_bytes": 524288,
        "min_sample_duration": "2s"
      }
    }
  ]
}
```

`urltest` 同样支持 `quality` 字段（与 `fallback` 一起使用），最简写法只写 `"enabled": true` 即可，其余参数走默认值：

```json
{
  "outbounds": [
    {
      "type": "urltest",
      "tag": "auto",
      "outbounds": ["node-a", "node-b", "node-c"],
      "url": "http://cp.cloudflare.com/generate_204",
      "interval": "3m",
      "fallback": {
        "enabled": true,
        "max_delay": "500ms"
      },
      "quality": {
        "enabled": true
      }
    }
  ]
}
```

默认值：

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `enabled` | `false` | 显式开启后才生效 |
| `interrupt_degraded_connections` | `true` | `loadbalance` 和 `urltest`：叶子节点新进入 `degraded` 且存在可用健康候选时，只中断该叶子节点的现存连接促使其重新连接；敏感节点组可设为 `false` 关闭 |
| `min_goodput_mbps` | `7` | 绝对下限；显式写 `0` 可关闭绝对规则 |
| `relative_floor` | `0.35` | 相对组内中位数的下限比例；显式写 `0` 可关闭相对规则 |
| `window` | `30m` | 样本统计窗口（滑动过期，每节点最多保留最近 256 条样本） |
| `min_samples` | `3` | 判定前所需的有效样本数 |
| `min_sample_bytes` | `524288` | 单连接计入统计的最小字节数（过滤小请求/心跳） |
| `min_sample_duration` | `2s` | 单连接最小活跃时长 |

行为说明：

- 样本不足的节点为 `unknown`，始终可用；只有达到最小样本数且吞吐低于阈值的节点才判为 `degraded`。
- 长连接周期采样自动适用于所有被采集的 TCP 出站连接，不按协议区分（Mieru、Sudoku 复用、AnyTLS 等都会自动覆盖）；周期样本推进字节基线，连接关闭时只记录剩余尾部，不会重复计数；空闲连接不产生样本。
- 嵌套组按真实叶子 outbound 统计，阈值按当前组内成员计算；`urltest` 的成员若是 `loadbalance` 组，由内层组做叶子筛选，外层不重复过滤。
- `loadbalance` 三种策略优先选择未降级成员；`urltest` 保持原 `fallback` 顺序与 `max_delay`，只跳过已知 `degraded` 成员；组内全部成员都 `degraded` 时自动放宽兜底，不会无节点可用。
- `loadbalance` 和 `urltest` 的 `quality` 默认开启 `interrupt_degraded_connections`（`urltest` 含启用 `fallback` 的情况）：当某个叶子节点新进入 `degraded` 且组内仍有可用且未降级的健康候选时，只中断该叶子节点的现存连接（普通连接与 TUN flow 均覆盖），让客户端自动重连并切换到其他节点；同一降级周期只触发一次，节点恢复健康后下一轮降级会再次生效。全部成员都降级、没有健康候选而只能放宽兜底时不会触发断线。敏感节点组可单独配置 `"quality": {"interrupt_degraded_connections": false}` 关闭此行为。
- `interrupt_exclude` 的全部排除规则（程序、包名、域名、端口、路径、规则集等）同样保护 `loadbalance` 的 `quality` 降级断线：命中任一排除条目的连接不会被质量降级断开，也不会被 `exclude_threshold` 断开；启用 `quality` 降级断线时即使未开启 `interrupt_exist_connections`，这些排除规则也会生效。
- `loadbalance` 原有 `exclude_threshold` 15 分钟熔断与 `interrupt_exist_connections` / `interrupt_exclude` 语义保持不变，并与 `quality` 降级断线共享连接追踪，各自触发但不重复冲突。`urltest` 原有的 `interrupt_exist_connections` 节点切换全局掐线逻辑也保持不变。若敏感组希望完全禁止任何断线，请同时设置 `interrupt_exist_connections: false` 与 `quality.interrupt_degraded_connections: false`。
- 仅统计 TCP 叶子连接；UDP 不参与吞吐筛选（按未知/可用处理）。
- **`relative_floor` 按同组中位数计算，不要把不同机场/不同订阅的节点混进同一个启用相对阈值的组**，否则中位数没有可比性。跨机场混用时请按机场分组，或关闭 `relative_floor` 仅用 `min_goodput_mbps`（也可显式设为 `0`）。
- Linux / Android / Windows 提供 TCP_INFO 数据（Windows 需 Windows 10 1703+ 或 Windows 11，使用 `SIO_TCP_INFO`/`TCP_INFO_v0` 且无需管理员权限）；其他平台样本始终不足，节点保持 `unknown` 可用。

**调参建议**：

- 默认 `min_goodput_mbps: 7` + `relative_floor: 0.35` 适合家庭宽带和常规视频/下载场景；如果节点整体带宽较低（例如移动网络或小水管节点），可把 `min_goodput_mbps` 调低到 `1`~`3`，或显式写 `0` 关闭绝对阈值。
- 组内混合了不同机场/不同订阅节点时，建议按机场拆分组，或把 `relative_floor` 显式设为 `0`，只用 `min_goodput_mbps` 判断。
- 不确定阈值时先用默认值观察；样本不足的节点不会立刻被剔除，只有窗口内积累到 `min_samples` 个有效吞吐样本后才会参与降级判定。
- 开启 `quality` 的 `urltest` 会在 debug 日志里多打印 `quality_pass=true/false`（`false` 表示本次只能放宽兜底选择 degraded 节点）；未开启时日志保持原样。

## 线路可用性优化（连接重试 + 入口故障转移）

两个功能都在 `route` 下，互相独立，建议一起开启。

### 连接重试 `route.connect_retry`

TCP 拨号（含出站握手）失败时，在把错误抛给应用之前，用**同一个出站**自动再试几次。重试发生在应用发送任何数据之前，对浏览器/应用完全透明——用户只会感觉"这次连上了"，而不是看到一次连接失败。

```json
{
  "route": {
    "connect_retry": {
      "enabled": true,
      "max_attempts": 5,
      "delays": ["0s", "1s", "1s", "2s"],
      "budget": "10s"
    }
  }
}
```

| 选项 | 默认 | 说明 |
|------|------|------|
| `enabled` | `false` | 开关 |
| `max_attempts` | `4` | 最多尝试次数（含第一次） |
| `delays` | `0s,1s,2s,3s` | 每次重试前等待时间，超出列表长度后重复使用最后一个值 |
| `budget` | `10s` | 总耗时上限，达到后不再重试 |

要点：

- 只对 TCP 生效，UDP 不重试。
- 重试不改变路由选择：出口节点/出口 IP 不变；若出站本身是 `loadbalance` 组，组内仍可能换成员。
- 只重试可能恢复的错误（连接重置、握手失败、单次拨号超时等）；地址非法、策略拒绝、调用方主动取消会立即返回。
- **同一次连接无论重试几次，熔断只记 1 次失败，强制测速也只触发 1 次**，不会因为重试把节点重复惩罚。
- 快速失败能跑满 `max_attempts`；慢超时受 `budget` 约束，通常 2 次左右就停止，总延迟不会叠加到几十秒。

### 入口故障转移 `route.entry_failover`

机场/服务商常用一个入口地址承载很多节点（按端口、SNI 或 Host 分发）。入口挂了，节点本身健康也连不上。开启后会自动从配置里已有的节点域名学习"共享入口池"，拨号时按延迟竞速多个入口，坏入口自动降级，不需要手写地址列表。

```json
{
  "route": {
    "entry_failover": {
      "enabled": true,
      "fallback_delay": "500ms",
      "refresh_interval": "10m",
      "max_candidates": 4,
      "min_shared_domains": 3,
      "max_zone_addresses": 8
    }
  }
}
```

| 选项 | 默认 | 说明 |
|------|------|------|
| `enabled` | `false` | 开关 |
| `fallback_delay` | `500ms` | 首个入口开始拨号后，等多久再并发下一个候选,如果多个入口质量基本相同导致第一次拨号成功时间相差不大，可以延时加大为800ms-1s以减少切换入口 |
| `refresh_interval` | `10m` | 多久重新解析一次节点域名，刷新入口池 |
| `max_candidates` | `4` | 单次拨号最多并发尝试几个入口 |
| `min_shared_domains` | `3` | 同一地址至少被几个节点域名共用，才认定为共享入口 |
| `max_zone_addresses` | `8` | 同一基础域名下地址数超过此值则不参与（典型 CDN，每节点独立 IP） |
| `include_zones` | 空 | 只对这些域名后缀启用 |
| `exclude_zones` | 空 | 这些域名后缀不启用 |

要点：

- 入口池由"配置中已有节点域名的 DNS 答案"自动推导，无需维护地址清单。
- 某域名只解析出一个可用地址时不启用竞速，走原来的拨号路径，行为不变。
- 只有**出站握手成功后**才把入口记为可用，避免 TCP 通了但协议不通被误判为健康。
- 地址必须被至少 `min_shared_domains` 个节点域名共用才纳入，防止把 CDN 边缘节点误认成共享入口。
- 与 `connect_retry` 分工：入口层负责"换入口"，重试层负责"同一路径再试一次"，总耗时由 `budget` 兜底。

### 推荐组合

```json
{
  "route": {
    "connect_retry": {
      "enabled": true,
      "max_attempts": 3,
      "delays": ["0s", "800ms", "2s"],
      "budget": "8s"
    },
    "entry_failover": {
      "enabled": true
    }
  }
}
```

线路稳定的环境可以只开 `entry_failover`；经常遇到入口掉线或握手重置的，两个一起开。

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
