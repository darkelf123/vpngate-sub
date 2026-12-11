# VPnGate 家宽节点池 · 订阅

自动收割 [VPN Gate](https://www.vpngate.net/) 的志愿者节点，做连通性实测 + 住宅性筛选，
产出 **Mihomo/Clash YAML** 与 **sing-box JSON** 两份订阅，每 30 分钟更新一次。

- 所有节点来自公开的 VPN Gate 志愿者网络
- 优选层只保留**住宅 ISP** 节点（`hosting=False`）
- 共享中继（`public-vpn-*`）降级到备胎层，只在优选层全灭时手动切换
- 每个节点发布前都做过**真实 OpenVPN 握手**（alive test）

---

### ⚠️ 订阅地址我导入clash，无法访问google，是不是规则没写好？

**答：规则没问题，是权限。** 2026-12-11 实测复现与定位：

| 测试 | 结果 |
|---|---|
| 发布 YAML 的字段完整性 | ✅ `type, server, port, proto, udp, username, password, cipher, data-ciphers, data-ciphers-fallback, auth, comp-lzo, ca, cert, key` —— 官方文档要求全在 |
| 证书内容 vs 原始 .ovpn | ✅ 逐字节一致（只差尾部换行，无害）|
| DNS 解析 google（走 mihomo 自己的 1053） | ✅ `142.251.152.119` 等真实 Google IP |
| `rules` 段 | ✅ `MATCH,节点选择` + `mode: rule`，无 GEOIP/GEOSITE 依赖 |
| **非 root 运行 mihomo** | ❌ **14/14 节点 EOF，alive=0** |
| **root 运行 mihomo** | ✅ **11/14 alive，出口 IP = 节点 IP（106.168.151.103）** |

**根因**：mihomo 的 openvpn 出站要为每个节点建一个 **TUN 虚拟网卡**
（官方文档 `dev`：*"虚拟网卡类型，当前仅支持 tun"*）→ 建 TUN 需要 **CAP_NET_ADMIN / root**。
非 root 时隧道建不起来 → 全部 EOF → 节点全红 → 没有可用出口 → google 打不开。

**这解释了主人的现象**：桌面版 Clash/Mihomo 客户端如果**没开管理员权限 / 没开 TUN 模式**，
就会看到「节点全红 + google 不通」。

> ⚠️ 注意：一旦节点全死而客户端仍开着系统代理，流量会**直接走直连**——
> 在被墙环境下表现为「google 打不开」，而不是「没有代理」。
> 本机实测到过这种情况：mihomo 全 EOF 时，curl 依然拿到了出口 IP，
> 但那个 IP 是**旁路由代理的出口**（GSL Networks/PacketHub），**不是任何 VPN Gate 节点**。

### ✅ 已做的三处加固（2026-12-11 已上线）

1. **DNS 出口组改用 `#节点选择`**（原来是 `#自动切换`）
   —— `#` 引用指向 fallback 组在部分 mihomo 版本上解析不到成员；改指 select 组更稳。
2. **DNS 加 `fallback` + `fallback-filter`**
   —— DoH 结果若落在保留/内网网段，判定为污染并改用 TLS 组重查。
   `fallback-filter` 只用 `ipcidr`，**不用 `geoip: true`**（后者会强制下载 Country.mmdb，
   路由器上首次启动容易卡住）。
3. **rules 加内网/保留网段 DIRECT**
   —— `0.0.0.0/8`、`10/8`、`100.64/10`、`127/8`、`169.254/16`、`172.16/12`、
   `192.168/16`、`224/4`、`240/4`。
   在路由器上尤其重要：否则访问自家 `192.168.x.x` 也会绕一圈 VPN。

### 📌 客户端必读：权限要求

| 客户端 | 要求 |
|---|---|
| **OpenClash**（路由器） | ✅ 天然有 root/TUN 权限 —— **首选场景** |
| Clash Verge Rev / FlClash（桌面） | ⚠️ **必须开 TUN 模式 + 管理员权限**，否则 OpenVPN 节点全红 |
| Mihomo 本体（非 root） | ❌ OpenVPN 出站不可用 |

**判断方法**：客户端里看节点延迟/延迟测试 —— 全是 `timeout`/`EOF` 就是权限不足，
不是节点坏了（同一时刻 root 下是 11/14 alive）。

---

## 订阅地址

### 1️⃣ Clash / Mihomo 系（推荐）

```
https://darkelf123.github.io/vpngate-sub/vpngate.yaml
```

| 客户端 | 支持 | 说明 |
|---|---|---|
| **OpenClash**（OpenWrt 路由器） | ✅ | 必须选 **Meta 内核**，版本 **≥ 1.19.26** |
| Clash Verge Rev | ✅ | 内核 ≥ 1.19.26 |
| FlClash | ✅ | 最新版内核 |
| Mihomo 本体 / OpenWrt | ✅ | |
| Clash for Android | ⚠️ | 旧版内核（<1.19.26）会显示 `Unknown proxy type` |
| Stash | ⚠️ | 内核偏旧，OpenVPN 出站支持不全 |

> **内核版本为什么重要**
> - `v1.19.25` —— mihomo **首次**加入 OpenVPN 出站
> - `v1.19.26` —— **才支持 CBC cipher**（VPN Gate 节点全部是 `AES-128-CBC`）
>
> 低于 1.19.26 的内核要么不认识 `type: openvpn`，要么握手失败（节点全红）。

**OpenClash 设置**
1. 文件管理 → 内核更新 → 选最新 mihomo（≥1.19.26）
2. 初次设置时选 **Meta (Mihomo) 内核**（不是 Premium 内核）
3. 配置管理 → 新建订阅 → 填上面的 URL → 订阅类型选 **Clash**
4. 更新周期建议 360 分钟（我们每 30 分钟更新一次，不用频繁刷）

---

### 2️⃣ sing-box 系 / v2rayN 等

```
https://darkelf123.github.io/vpngate-sub/vpngate-singbox.json
```

这份**不是**常规订阅，而是把节点池暴露成一个**本地 SOCKS5 / HTTP 代理**。
客户端连 `127.0.0.1:7890`，流量从日本住宅 ISP 出去。

**它存在的意义**：v2rayN / v2rayNG / Shadowrocket 的订阅解析层只认
`vmess://` / `vless://` / `ss://` / `trojan://` 这类 URI，
**不认 Clash YAML，也没有 OpenVPN 的 URI 形式** —— 所以纯订阅格式救不了它们。
用本地 SOCKS 中转可以绕开这个限制。

**用法**

```bash
# 1) 需要 sing-box ≥ 1.14.0（OpenVPN endpoint 支持）
#    稳定版 1.14.9 有 endpoint 但本配置需要 endpoint 作为 route target，
#    实测 1.15.0-alpha.18 可用；1.14.9 可校验但 endpoint 不参与路由
sing-box run -c vpngate-singbox.json

# 2) 客户端连本地代理
#    v2rayN: 服务器 → 添加 [Socks] 服务器 → 127.0.0.1 : 7890
```

**为什么不能用 v2rayN 直接订阅这个 JSON**：v2rayN 的订阅解析层不处理 sing-box 专属 JSON，
且 OpenVPN 不在它的协议列表（VMess / shadowsocks / SOCKS / VLESS / trojan / Hy2 / TUIC /
WireGuard / Anytls）里。**SOCKS 是它支持的**，所以走 SOCKS 中转。

> ⚠️ 路由模式下 sing-box 需要 **root / TUN 权限**建隧道；
> `certificate_profile: insecure` 是必需项（按 IP 连接但服务端证书是域名）。

---

## 节点结构

两个订阅的**节点集完全一致**（同一个存活快照 + 同一套排位逻辑）：

```
优选    urltest   住宅 ISP 节点（hosting=False）
备胎    urltest   共享中继（public-vpn-*），延迟低但会分流
节点选择 selector  默认优选，可手动切备胎
```

Clash 版还有一层 `自动切换`（fallback：优选→备胎自动降级）；
sing-box 没有 `fallback` 类型（实测 `sing-box check` 拒绝），所以用 selector 表达。

---

## 数据来源与免责

- 节点来自 [VPN Gate Academic Experimental](https://www.vpngate.net/) 的公开 API
- VPN Gate 节点由志愿者提供，**随时可能下线**
- 出口 IP 可能与节点服务器地址不同；本项目在**筛选阶段**用 ASN/ISP 判定住宅性
- 请遵守当地法律与 VPN Gate 的使用条款，仅用于合法用途

## 仓库

源码与构建脚本：<https://github.com/darkelf123/vpngate-sub>
