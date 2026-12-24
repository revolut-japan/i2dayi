# i2dayi · Surge 分流规则

Surge 规则集（RULE-SET），按服务拆分，每家银行、支付或 App 一个文件。目前有 **105** 个，覆盖日本、韩国、港澳台、东南亚、欧洲和美国。

> **English:** A collection of 105 per-service [Surge](https://nssurge.com/) rule sets for banks, e-wallets, credit bureaus, carriers and everyday apps across Asia, Europe and the US. Each file lists the domains used by one service, so its traffic can be sent through the region you choose. Add a file with `RULE-SET,<raw URL>,<policy>`.

## 使用方法

规则文件的地址格式：

```
https://raw.githubusercontent.com/revolut-japan/i2dayi/main/文件名.conf
```

在 Surge 配置的 `[Rule]` 里引用，最后一项换成你自己的策略组名称：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/revolut-japan/i2dayi/main/PayPay.conf,Japan
RULE-SET,https://raw.githubusercontent.com/revolut-japan/i2dayi/main/Monzo.conf,UK
RULE-SET,https://raw.githubusercontent.com/revolut-japan/i2dayi/main/Chase.conf,US
```

然后在 Surge 的「外部资源」里更新一次。在「最近请求」里看到命中的规则是 `RULE-SET`，就说明生效了。

### 注意

- 要用 `raw.githubusercontent.com` 的地址。`github.com/.../blob/...` 是网页，Surge 读不出规则。
- 类型选 **RULE-SET**，不是 DOMAIN-SET。
- 规则从上往下匹配。把这些规则集放在广告、国外代理等通用规则**前面**。
- 同时使用英国和美国版本时（Equifax、Experian、Credit Karma），把 `UK` 文件放在 `US` 文件前面。
- `Wise.conf` 带有范围较宽的关键词 `wise`，建议放在最后。

## 规则列表

| 地区 Region | 数量 | 规则文件 Rule files |
|---|---|---|
| 🇯🇵 日本 Japan | 22 | [Yahoo! JAPAN](YahooJapan.conf) · [PayPay](PayPay.conf) · [メルカリ / メルペイ](Mercari.conf) · [NTT docomo](Docomo.conf) · [au](au.conf) · [UQ mobile](UQmobile.conf) · [povo](povo.conf) · [SoftBank](SoftBank.conf) · [楽天モバイル](RakutenMobile.conf) · [MyJCB](MyJCB.conf) · [Kyash](Kyash.conf) · [FamiPay](FamiPay.conf) · [セブン-イレブン](SevenEleven.conf) · [ローソン](Lawson.conf) · [Suica](Suica.conf) · [ICOCA](ICOCA.conf) · [Ponta](Ponta.conf) · [Vポイント](VPoint.conf) · [Vプリカ](VPreca.conf) · [バンドルカード](Bundle.conf) · [MIXI M](MIXIM.conf) · [ANA マイレージ](ANAMileage.conf) |
| 🇰🇷 韩国 South Korea | 8 | [Naver / Naver Pay](Naver.conf) · [Daum](Daum.conf) · [Nate](Nate.conf) · [BAND](Band.conf) · [Toss](Toss.conf) · [PAYCO](Payco.conf) · [KakaoBank](KakaoBank.conf) · [Hyundai Card](HyundaiCard.conf) |
| 🇭🇰 香港 Hong Kong | 12 | [中银香港](BOCHK.conf) · [渣打香港](SCHK.conf) · [大新银行](DahSing.conf) · [ZA Bank](ZABank.conf) · [livi bank](Livi.conf) · [中信银行（国际）](CNCBI.conf) · [WeLab Bank](WeLabBank.conf) · [大象银行（原天星银行）](EleBank.conf) · [蚂蚁银行（香港）](AntBankHK.conf) · [Mox](Mox.conf) · [工银亚洲](ICBCAsia.conf) · [建行（亚洲）](CCBHK.conf) |
| 🇲🇴 澳门 Macau | 2 | [蚂蚁银行（澳门）](AntBankMO.conf) · [建行（亚洲）澳门](CCBMO.conf) |
| 🇹🇼 台湾 Taiwan | 2 | [Dcard](Dcard.conf) · [KKBOX / KKTV / KKTIX](KKBOX.conf) |
| 🇸🇬 新加坡 Singapore | 1 | [OCBC](OCBC.conf) |
| 🇲🇾 马来西亚 Malaysia | 4 | [Touch 'n Go eWallet](TNG.conf) · [Boost](Boost.conf) · [BigPay](BigPay.conf) · [MAE / Maybank](MAE.conf) |
| 🇹🇭 泰国 Thailand | 1 | [TrueMoney](TrueMoney.conf) |
| 🇵🇭 菲律宾 Philippines | 6 | [GCash](GCash.conf) · [Maya](Maya.conf) · [Security Bank](SecurityBank.conf) · [RCBC](RCBC.conf) · [CIMB Bank PH](CIMBPH.conf) · [BPI](BPI.conf) |
| 🇮🇩 印尼 Indonesia | 4 | [Bank Jago](Jago.conf) · [DANA](DANA.conf) · [GoPay / Gojek](GoPay.conf) · [myBCA](myBCA.conf) |
| 🇬🇧 英国 United Kingdom | 24 | [Lloyds Bank](Lloyds.conf) · [Halifax](Halifax.conf) · [Bank of Scotland](BankOfScotland.conf) · [Barclays](Barclays.conf) · [Santander](Santander.conf) · [TSB](TSB.conf) · [Nationwide](Nationwide.conf) · [The Co-operative Bank](CoOperativeBank.conf) · [Monzo](Monzo.conf) · [Zopa](Zopa.conf) · [Revolut](Revolut.conf) · [Wise](Wise.conf) · [iFAST Global Bank](iFastGB.conf) · [LemFi](LemFi.conf) · [Yonder](Yonder.conf) · [Zable](Zable.conf) · [Aqua](Aqua.conf) · [Marbles](Marbles.conf) · [ClearScore](ClearScore.conf) · [TotallyMoney](TotallyMoney.conf) · [MoneySuperMarket](MoneySuperMarket.conf) · [Credit Karma UK](CreditKarmaUK.conf) · [Equifax UK](EquifaxUK.conf) · [Experian UK](ExperianUK.conf) |
| 🇸🇪 瑞典 Sweden | 1 | [Klarna / Sofort](Klarna.conf) |
| 🇩🇪 德国 Germany | 2 | [N26](N26.conf) · [BBVA Germany](BBVA-DE.conf) |
| 🇺🇸 美国 United States | 16 | [Chase](Chase.conf) · [Bank of America](BankOfAmerica.conf) · [Wells Fargo](WellsFargo.conf) · [Citi](Citi.conf) · [Capital One](CapitalOne.conf) · [American Express](Amex.conf) · [SoFi](SoFi.conf) · [Chime](Chime.conf) · [Varo](Varo.conf) · [Venmo](Venmo.conf) · [OnePay](OnePay.conf) · [Credit Karma US](CreditKarmaUS.conf) · [Equifax US](EquifaxUS.conf) · [Experian US](ExperianUS.conf) · [TransUnion US](TransUnionUS.conf) · [Meta AI / Muse](Muse.conf) |

另外还有 [RiotGames.yaml](RiotGames.yaml)（Clash classical 格式）。

## 文件格式

每行一条规则，不带策略名称：

```
DOMAIN-SUFFIX,example.com
DOMAIN,api.example.com
DOMAIN-KEYWORD,example
```

- 域名主要来自各服务的官网、登录页和页面脚本，大部分用 DNS 记录核对过归属。
- 停放、待售、归属不明的域名，以及很多网站共用的第三方服务，一般不收录。
- 只在 App 内部使用的域名从网页上查不到，可能有遗漏。

## 反馈

发现漏掉或写错的域名，欢迎提 [Issue](https://github.com/revolut-japan/i2dayi/issues) 或 Pull Request，请附上服务名称和域名。

## 声明

这是个人维护的非官方项目，与 Revolut 以及列表中的任何银行、公司都没有关联。名称和商标归各自的所有者。

*This is an unofficial personal project. It is not affiliated with or endorsed by Revolut or any other company listed here.*

## 许可证

规则文件和文档使用 [MIT 许可证](LICENSE)。仓库里的图片、图标和商标不在授权范围内。
