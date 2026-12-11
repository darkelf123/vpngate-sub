# VPnGate 家宽节点池 → Mihomo 订阅

自动收割 VPN Gate 志愿者节点，产出可直接导入 Clash / Mihomo 的订阅。

## 订阅地址

```
https://darkelf123.github.io/vpngate-sub/vpngate.yaml
```

## 分层结构

生成的 YAML 有三个代理组：

| 组 | 类型 | 内容 |
|---|---|---|
| **优选** | url-test | 主池节点，按「干净 → proxy-only → 未知」排位，干净家宽优先 |
| **备胎** | url-test | public-vpn 共享中继（筑波大学公共中继，一个 IP 挂上万用户，只当兜底） |
| **自动切换** | fallback | 优选优先，全灭才落备胎 |

排位在这里真正生效：中继**永远不会**抢在干净家宽前面。

## 更新频率

每 30 分钟收割一次，由 `scripts/publish_subscription.py` 推送。

## ⚠️ 使用须知

- 节点来自 VPN Gate 公开志愿者清单，**稳定性无保证**，随时可能失效。
- 部分节点是**共享中继**（见「备胎」组），出口 IP 会暴露在大量用户面前，不适合需要干净出口的场景。
- 节点明文凭据是 VPN Gate 的公开账号 `vpn/vpn`，**任何拿到本订阅的人都能使用**。
- 请自用，不要转售或用于违法用途。

## 数据来源

[VPN Gate](https://www.vpngate.net/) Academic Experimental Server (筑波大学)
