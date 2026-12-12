# vpngate-clash-sub

VPN Gate 日韩家宽 Clash / Mihomo 自动更新订阅。

## 订阅链接

```
https://raw.githubusercontent.com/JFZRYS/vpngate-clash-sub/main/vpngate-jp-kr.yaml
```

在 Clash / Mihomo 客户端里新建订阅，粘贴上面这个链接，更新间隔建议设为 3 小时以内。

## 内容

- 日本 8 个节点 + 韩国 8 个节点，共 16 个，全部 TCP OpenVPN
- 分组：`自动切换-JP` / `自动切换-KR` / `自动切换` / `节点选择`
- 每 3 小时由 GitHub Actions 自动重新生成并提交，见 `.github/workflows/refresh.yml`

## 来源与生成方式

- 节点来源：筑波大学 VPN Gate 公开志愿者清单（`https://www.vpngate.net/api/iphone/`），经 jsDelivr 镜像拉取快照后生成
- 生成脚本：`scripts/build_clash.py`，来自 [erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub)（MIT）
- 生成时用 ip-api.com 检查 IP 的 proxy/hosting 标记，机房段只作备胎

## 要求与警告

- 客户端内核必须 ≥ Mihomo 1.19.34，否则 OpenVPN 节点无法识别、导入全红。推荐最新版 FlClash、Clash Verge Rev。
- 只有日韩，没有美区/加区。
- 节点是公开志愿者家宽，池子很薄、半衰期约 1–2 周，单个节点随时会死，靠自动切换续命。
- 日本前几个节点是 `public-vpn` 公共中继，一个 IP 上万人共用，风控标记很重。
- 重要账号、密码、支付不要走这条线，只适合侦察、比价、看地区内容。
- 在中国大陆裸连 OpenVPN 握手基本会被干扰，需要机场前置或 Cloudflare Worker 前置才能用；人在海外可直连。
