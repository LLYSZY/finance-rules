# finance-rules

自用的英国金融 App 纯域名分流规则，基于 [@0xmason](https://github.com/masonweb3/finance-rules) 的仓库 Fork 并补充了 HSBC UK 和 PayPal UK。平时切梯子刷推、用 AI 的时候防止银行 App 跟着串 IP。

规则里只有 `DOMAIN` 和 `DOMAIN-SUFFIX`，不含任何节点、IP 或个人配置。

## 规则列表

- **文件**：`uk-finance.list`（共 109 条）
- **覆盖**：Lloyds（35）、Zopa（27）、Monzo（21）、Zilch（20）、HSBC UK（5）、PayPal UK（1）
- **订阅地址**：`https://raw.githubusercontent.com/LLYSZY/finance-rules/main/uk-finance.list`

> 注：HSBC UK 和 PayPal UK 只收了英国专属域名（`hsbc.co.uk`、`hsbc.uk`、`paypal.co.uk` 等），不会影响港汇、陆汇或其他地区的 PayPal。

## 用法

把这条规则放进配置最顶部（一定要排在去广告和通用规则前面，不然容易被 `.uk` 或 `appsflyer` 之类的规则抢走），策略组直接手动选死一个固定的英国住宅节点，别用自动测速切节点。

### Clash / Mihomo / OpenClash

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

在 `rules:` 最上面加一行（策略组名按你自己的改）：

```yaml
rules:
  - RULE-SET,uk-finance,英国金融
```

### Surge

在 `[Rule]` 最上面加：

```ini
RULE-SET,https://raw.githubusercontent.com/LLYSZY/finance-rules/main/uk-finance.list,英国金融
```

### Shadowrocket

配置 → 编辑配置 → 规则 → 添加规则 → 类型选 `RULE-SET`，填上面的订阅地址，策略选固定的英国节点，最后拖到规则最顶部就行。
