# finance-rules

海外金融 App 纯域名分流规则集（防切梯子刷推、用 AI 时手滑串 IP），按实机抓包整理。

- 仅包含 `DOMAIN` / `DOMAIN-SUFFIX` 纯域名规则
- 零节点信息、零私网地址、零裸 IP（避免共享 CDN IP 误拐其他站点）
- 维护：[@0xmason](https://x.com/0xmason)

## 现有规则

| 文件 | 覆盖银行 / 机构 | 条数 | Raw 订阅链接 |
|---|---|---|---|
| `uk-finance.list` | Lloyds（小马）35 · Zopa 27 · Monzo 21 · Zilch 20 · HSBC UK 5 · PayPal UK 1 | 109 | `https://raw.githubusercontent.com/LLYSZY/finance-rules/main/uk-finance.list` |

## 使用前两条硬性要求

1. **必须排在通用规则和去广告规则最前面**：实测把这 103 条放在常见通用规则后面，会被抢走 50 条（其中 `appsflyer` 直连会抢走 Zopa / Zilch 的 20 条，直接落到国内 IP；`.uk` 通用代理抢 18 条；`sentry` / `aws` 等抢 12 条）。
2. **策略组手动锁死英国固定家宽**：策略组类型选手动选择（`select`），不要挂 `url-test` / 自动测速切换节点。

## 导入方法

### Surge

在 `[Rule]` 最顶部加入：

```ini
RULE-SET,https://raw.githubusercontent.com/LLYSZY/finance-rules/main/uk-finance.list,英国金融
```

### Clash / Mihomo

在 `rule-providers` 中添加：

```yaml
rule-providers:
  uk-finance:
    type: http
    behavior: classical
    format: text
        url: "https://raw.githubusercontent.com/LLYSZY/finance-rules/main/uk-finance.list"
    path: ./ruleset/uk-finance.list
    interval: 86400
```

并在 `rules:` 最顶部加入：

```yaml
rules:
  - RULE-SET,uk-finance,英国金融
```

### Shadowrocket（小火箭）

配置 → 编辑配置 → 规则 → 添加规则 → 类型选 `RULE-SET` → 填入上面的 Raw 订阅链接 → 策略选你的英国固定家宽节点或手动策略组 → 将该条规则拖到最顶部。

## 说明

- 不使用宽泛的 `DOMAIN-KEYWORD`（例如 `lloyds` 会波及劳合社保险，`zilch` 会波及同名租车品牌）。
- 仅作个人分流规则整理分享，使用前请按自己的策略组名称替换示例里的 `英国金融`。
