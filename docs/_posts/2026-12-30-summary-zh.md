---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 138 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：默认配置下可远程触发的 Linux 内核内存破坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌测试环境遭未授权外泄，涉及员工凭据与两款模型代码](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 移除 Claude Desktop 中静默扫描设备的模块](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [美国法官叫停 Kalshi、Coinbase 等平台单只股票永续合约，暂停七天](#item-finance-news-1) ⭐️ 8.0/10
2. [美国空袭古巴后美债未获避险买盘，10 年期收益率盘中升至 5.10%](#item-finance-news-2) ⭐️ 8.0/10
3. [上海发布“模塑申城”实施方案，提出 2028 年人工智能产业规模超 8500 亿元](#item-finance-news-3) ⭐️ 8.0/10
4. [440 亿美元七年期美债拍卖需求疲弱，尾差创三年最大](#item-finance-news-4) ⭐️ 7.0/10
5. [谷歌预计 2027 年 AI 芯片产量追平英伟达，Meta 拟租用其 TPU 算力](#item-finance-news-5) ⭐️ 7.0/10
6. [谷歌确认圣诞期间遭入侵，两款 Gemini 4 模型代码被盗](#item-finance-news-6) ⭐️ 7.0/10
7. [2026 年中国十大商业事件盘点：存储巨头、机器人上市与汽车出口破千万](#item-finance-news-7) ⭐️ 7.0/10
8. [高盛下调美国四季度 GDP 增速预期至 1.9%](#item-finance-news-8) ⭐️ 7.0/10
9. [零跑完成百万辆年销目标，设轮值 CEO 并定下 2027 年 140 万辆目标](#item-finance-news-9) ⭐️ 7.0/10
10. [平安人寿增持农业银行 H 股，持股比例升至 25.10%](#item-finance-news-10) ⭐️ 7.0/10
11. [美国私募信贷基金赎回受限：Ares 约 7 亿美元请求顺延](#item-finance-news-11) ⭐️ 7.0/10
12. [中国创新药出海创纪录：授权交易总额 1620 亿美元，首付款占全球 63%](#item-finance-news-12) ⭐️ 7.0/10
13. [摩尔线程发布 96GB 显存显卡 S180，并公布全国产化“庐山”工程与十万卡集群方案](#item-finance-news-13) ⭐️ 7.0/10
14. [蚂蚁灵波完成 60 亿元 A 轮融资，投资方入股估值分三档](#item-finance-news-14) ⭐️ 7.0/10
15. [巴克莱测算：Anthropic 每收 1 美元，算力开支将升至 1.17 美元](#item-finance-news-15) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 8.0/10

一个名为 constantterm/gln 的 GitHub 仓库声称给出了数域上 GL\_n 的朗兰兹互反律以及广义黎曼猜想的证明，相关讨论出现在 Hacker News 上。目前可获得的材料只有仓库标题、一个被截断的《科学美国人》链接和社区评论，没有经过同行评审或独立验证的证明细节，因此这些主张尚不能确认。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领是一组关于数论、自守形式理论与几何之间联系的猜想，由数学家罗伯特·朗兰兹提出。数域上 GL\_n 的朗兰兹互反律是该纲领中最受关注的特例之一，而广义黎曼猜想则是关于黎曼 ζ 函数及更一般 L 函数零点分布的著名猜想。

**「社区讨论」** 有评论者认为，如果该证明成立，将同时解决 ProofAtlas 开放问题清单中的多项问题，包括朗兰兹互反律、数域上椭圆曲线的模性、Fontaine–Mazur 猜想、广义 Ramanujan 猜想和 weight-monodromy 猜想等，但该评论者也表示不确定 Fontaine–Mazur 是否得到完整结果。另有评论者根据代码的 100 列换行特征推测作者可能是 Alpoge 或其合作者，并称仓库包含此前被涂黑版本的未涂黑内容；这些均为社区推测，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#number theory`, `#research`, `#open problems`, `#hacker news`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：默认配置下可远程触发的 Linux 内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP 披露了一个在默认配置下可远程触发的 Linux 内核内存破坏漏洞，并给出了缓解措施。该问题与 IPv6 套接字处理 ICMP 错误时的地址混淆有关：tcp\_v4\_err\(\) 和 udp\_err\(\) 按 IPv4 地址字段查找发送被引用数据包的套接字，可能命中从未发送过 IPv4 流量的 IPv6 套接字，而这类套接字在相关字段中保存的是 LOOPBACK4\_IPV6 占位地址 127.0.0.6，远程发送方可以借此触发错误路径。披露同时指出影响范围并非“所有版本”，7.4 不受影响，且修复已经可用。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞对应 CVE-2026-157840，Linux 内核的修复方向是让 IPv4 侧忽略来自从未发送过 IPv4 流量的 IPv6 套接字的 ICMP 错误。此前 tcp\_v4\_err\(\) 与 udp\_err\(\) 仅依据被引用数据包的 IPv4 地址字段反查套接字，因此 IPv6 套接字中的 127.0.0.6 占位地址会被误匹配。

**「影响与缓解」** 受影响系统需要在修复内核可用前采取临时缓解：社区指出邮件列表归档中的 iptables 命令被破坏（部分内容被识别为电子邮件地址），正确写法为 \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP\`。评论还指出，修复覆盖的是 ICMPv4 方向，反向情形（ICMPv6 数据包中携带 IPv4 映射地址）仍可能出现，但只会覆盖错误的路由，不会造成内存破坏。

**「社区讨论」** 有评论者以 OpenBSD 移除 IPv6 套接字使用 IPv4 的能力为例，认为这类“便利性”特性会带来不必要的内核复杂度；也有人质疑为何漏洞常在补丁发布后才公开，并强调“影响所有版本”的说法不准确，因为 7.4 并不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-157840">CVE-2026-157840 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2026-157840">2608236 – (CVE-2026-157840) CVE-2026-157840 kernel: kernel ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#memory-corruption`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境遭未授权外泄，涉及员工凭据与两款模型代码](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌报告称，其一个独立云测试环境发生未授权外泄，攻击者利用涉及员工凭据的漏洞，获取了两款广泛可用的 AI 模型的代码副本。谷歌表示，未发现攻击者访问了其他模型，也未发现用户数据泄露。由于公开内容仅为博客节选，具体技术细节和影响范围仍不明确。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 据谷歌博客，事件发生在 2026 年 12 月 24 日至 25 日，涉事环境是一个托管 Gemini 模型的独立云测试环境。谷歌称，攻击者通过涉及员工凭据的漏洞进入该环境，并获取了两款广泛可用 AI 模型的代码副本。

**「影响」** 谷歌称未发现用户数据泄露，也未发现其他模型被访问，因此直接受影响的是其专有模型代码的保护。评论者指出，即便谷歌部署了 Zero Trust 等访问控制措施，员工凭据仍可能成为突破口，这使测试环境的凭据管理和最小权限控制成为需要关注的问题。

**「社区讨论」** 部分评论者认为，谷歌主动公开一起未涉及用户数据的事件值得注意，并质疑其披露动机。另有评论者指出，博客先说获取了两款“广泛可用”模型的代码，随后又称未访问“其他模型”，措辞令人困惑，猜测被窃取的可能是推理引擎等组件而非模型权重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#security`, `#AI models`, `#Google`, `#data exfiltration`, `#open weights`

---

<a id="item-tech-news-4"></a>
### [Anthropic 移除 Claude Desktop 中静默扫描设备的模块](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 7.0/10

Anthropic 已从 Claude Desktop 中移除一个未公开的“Umber Finch”模块。该模块会静默执行原生系统查询并汇总设备数据，被开发者 WildVariable 逆向发现后引发“间谍软件”指控。据 The Verge 报道，该模块对其 PC 执行了 153 次原生系统查询，生成包含 136 个数据字段的报告，涉及硬件规格、安全软件乃至用户活动。Anthropic 在支持文章中称其为“欺诈预防测试”，但未在事前披露。

rss · The Verge AI · 12月29日 11:11

**「背景」** Anthropic 在更新后的 Claude 支持文章中说明，这项欺诈预防测试仅覆盖不到 10% 的 Free、Pro、Max 和 Ultra 账户，未在 Team 或 Enterprise 账户上运行，并已通过更新 Claude Desktop 将其移除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude | Claude Help Center</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Claude Desktop`, `#Anthropic`, `#reverse engineering`, `#software transparency`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国法官叫停 Kalshi、Coinbase 等平台单只股票永续合约，暂停七天](https://wallstreetcn.com/articles/3789168) ⭐️ 8.0/10

12 月 29 日，美国曼哈顿联邦地区法官 Lorna Schofield 发布禁令，要求 Kalshi、Coinbase 和 Kraken 旗下 Bitnomial 在七天内暂停交易 CFTC 此前批准的单只股票永续合约，直至诉讼有进一步结果。法官认定这些产品很可能属于应受 SEC 更严格监管的“证券类掉期”，并警告其高杠杆会给散户带来重大风险。

rss · 华尔街见闻 · 12月29日 21:32

**「背景」** 单只股票永续合约允许交易者在不持有股票的情况下，对苹果、Alphabet、沃尔玛等蓝筹股的涨跌进行杠杆押注，且没有到期日、无需展期。据彭博援引法官文件数据，Kalshi 是首个上线该产品的平台，随后 Bitnomial 和 Coinbase 跟进，日名义交易额已超过 10 亿美元；今年 11 月，由 Cboe、Citadel Securities 等支持的资本市场联盟协会（CMAA）起诉 CFTC，指控其无权批准此类合约。

**「影响」** 裁决公布后，Coinbase 股价周二收跌 1.71%，而提起或支持诉讼的 Cboe 和 CME Group 分别上涨 1.0%和 0.6%；法官同时认可 CMAA 成员因客户转向监管较松的“股票替代品”而面临交易收入流失。

**标签**: `#regulation`, `#crypto`, `#derivatives`, `#equities`, `#CFTC/SEC jurisdiction`

---

<a id="item-finance-news-2"></a>
### [美国空袭古巴后美债未获避险买盘，10 年期收益率盘中升至 5.10%](https://wallstreetcn.com/articles/3789143) ⭐️ 8.0/10

美国空袭古巴后，美债未能延续避险买盘，周二 10 年期美债收益率盘中一度升至 5.10%，较前一日上行 8 个基点，势将创 11 月中旬以来最高收盘。

rss · 华尔街见闻 · 12月29日 11:36

**「背景」** 周一美国对古巴发动空袭后，债券最初获得避险买盘，周二抛售抹去了这部分涨幅；投资者正在评估美国国防开支可能上升对财政状况和通胀的影响，特朗普威胁称若与古巴的谈判无果将采取进一步军事行动。

**「影响」** 债市走弱波及全球，日本 10 年期国债收益率上行 7 个基点至 2.80%，英国和德国同期收益率分别上行 9 个基点和 6 个基点，至 5.12%和 3.32%；利率互换市场定价显示，美联储下月加息 25 个基点的概率约为 90%。

**标签**: `#US Treasuries`, `#global bond yields`, `#geopolitics`, `#inflation`, `#Federal Reserve`

---

<a id="item-finance-news-3"></a>
### [上海发布“模塑申城”实施方案，提出 2028 年人工智能产业规模超 8500 亿元](https://wallstreetcn.com/articles/3789099) ⭐️ 8.0/10

上海市人民政府办公厅印发《上海市关于深入推进“模塑申城”加快智能经济发展的实施方案》，提出到 2028 年重点领域智能体应用普及率达到 85%、带动人工智能产业规模超 8500 亿元，并实施前沿模型“攀峰”计划攻关十万亿参数级基础模型。

rss · 华尔街见闻 · 12月29日 03:38

**「背景」** 该方案是为落实国务院《关于深入实施“人工智能+”行动的意见》而制定，并明确加大算力券、模型券等政策支持力度。

**「影响」** 方案还提出推动 2 万台具身智能机器人实景应用、孵化人工智能相关创新企业 3000 家以上，相关目标若落地将影响上海本地算力服务、机器人和智能终端等产业。

**标签**: `#AI policy`, `#China`, `#industrial policy`, `#computing infrastructure`, `#embodied AI`

---

<a id="item-finance-news-4"></a>
### [440 亿美元七年期美债拍卖需求疲弱，尾差创三年最大](https://wallstreetcn.com/articles/3789170) ⭐️ 7.0/10

美国财政部 12 月 29 日完成 440 亿美元 7 年期国债标售，最高得标利率为 4.985%，较发行前交易水平高出 1.5 个基点，形成 1.5 个基点的尾部利差，为 2023 年 12 月以来最大；投标倍数降至 2.296，为 2021 年 12 月以来最低，也低于过去六场标售 2.47 的均值。

rss · 华尔街见闻 · 12月29日 22:17

**「背景」** 尾部利差指得标利率高于拍卖前市场交易水平的幅度，通常被视为需求偏弱的信号；本次标售是 2026 年美国国债发行的最后一场附息国债拍卖，此前一周内已有两场标售表现欠佳。

**「影响」** 通常代表海外央行和国际投资者的间接竞标者仅获配 50.53%，为 2021 年 2 月以来最低，一级交易商被迫承接 15.46%的份额，为 2023 年 12 月以来最高；市场对 2027 年美国国债发行规模进一步扩大的担忧随之升温，但这一发行前景目前只是市场预期。

**标签**: `#US Treasuries`, `#Treasury auctions`, `#bond market`, `#interest rates`, `#fiscal supply`

---

<a id="item-finance-news-5"></a>
### [谷歌预计 2027 年 AI 芯片产量追平英伟达，Meta 拟租用其 TPU 算力](https://wallstreetcn.com/articles/3789165) ⭐️ 7.0/10

据路透社 12 月 29 日报道，两名知情人士称，谷歌预计 2027 年其在台积电等代工厂的 AI 芯片产量将与英伟达大致持平；另一名知情人士称，Meta 已同意租赁谷歌与黑石支持的合资企业 Crux AI 所掌握的 2027 年大部分谷歌张量处理器（TPU）算力。

rss · 华尔街见闻 · 12月29日 19:04

**「背景」** 英伟达长期凭借 AI 计算主导地位对客户拥有较强议价权，而谷歌正加速向自有数据中心以外的客户销售自研 AI 芯片；报道称，一年前买家还不愿公开讨论英伟达的替代方案，如今越来越多客户愿意将 AMD 和谷歌芯片纳入讨论。

**「影响」** 报道称，部分英伟达经销商近几个月遭遇的客户订单取消有所增加，但路透指出这些变化对英伟达短期财务表现的影响可能有限，英伟达此前表示产品仍供不应求，并预计下一财年营收增长 75%。

**标签**: `#AI chips`, `#Nvidia`, `#Google TPU`, `#semiconductor competition`, `#corporate governance`

---

<a id="item-finance-news-6"></a>
### [谷歌确认圣诞期间遭入侵，两款 Gemini 4 模型代码被盗](https://wallstreetcn.com/articles/3789156) ⭐️ 7.0/10

谷歌在官方博客确认，2026 年 12 月 24 日至 25 日，攻击者利用涉及员工登录凭证的漏洞，从托管 Gemini 模型的独立云端测试环境获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码副本。谷歌称已阻断攻击者访问，并表示没有迹象显示模型被篡改、存在内部人员参与，或客户、用户及训练数据遭未经授权访问。

rss · 华尔街见闻 · 12月29日 15:59

**「背景」** 据路透社报道，这是硅谷大型科技公司最早公开披露的 AI 技术失窃事件之一；就在谷歌发布声明的两天前，法国 AI 企业 Mistral 也宣布其测试环境遭遇一起“安全事件”，但未说明具体时间和受影响的技术或数据。

**「影响」** 谷歌未披露被盗代码的规模、是否涉及模型权重，以及攻击者能否据此复现模型，因此此次失窃的实际影响仍待评估；谷歌呼吁行业加强联合防御，并正与执法部门合作调查。

**标签**: `#AI security`, `#cyberattack`, `#Google`, `#Gemini`, `#technology sector`

---

<a id="item-finance-news-7"></a>
### [2026 年中国十大商业事件盘点：存储巨头、机器人上市与汽车出口破千万](https://wallstreetcn.com/articles/3789145) ⭐️ 7.0/10

华尔街见闻的 2026 年中国商业年度盘点显示，长鑫科技 7 月 27 日登陆科创板，收盘市值 3.28 万亿元并超越工商银行成为 A 股市值最高公司，8 月 17 日市值进一步突破 4 万亿元；宇树科技 8 月 19 日上市首日开盘对应市值超过 4400 亿元；中国汽车工业协会数据显示，前 11 个月汽车出口 1030.3 万辆，同比增长 62.4%，年度出口规模首次突破 1000 万辆。

rss · 华尔街见闻 · 12月29日 13:06

**「背景」** 该文为年终回顾性盘点，将芯片、机器人、汽车、大模型、创新药和商业航天等领域的进展并列呈现，并指出这些企业接下来要面对技术突破如何转化为商业订单、高研发投入如何换来持续收入，以及万亿估值需要怎样的盈利能力来支撑。

**「影响」** 同一组数据显示，前 11 个月国内汽车销量 1907.3 万辆、同比下降 23%，前 10 个月汽车行业利润 2867 亿元、同比下降 26%，销售利润率降至 3.2%，这推动比亚迪、奇瑞、吉利等车企加快海外建厂和本地化产能布局。

**标签**: `#China equities`, `#semiconductors`, `#robotics`, `#auto exports`, `#IPO`

---

<a id="item-finance-news-8"></a>
### [高盛下调美国四季度 GDP 增速预期至 1.9%](https://wallstreetcn.com/articles/3789148) ⭐️ 7.0/10

高盛 12 月 28 日发布的报告将美国第四季度 GDP 增速追踪预期下调 0.3 个百分点至 1.9%（环比折年率），跌破 2%，原因是 11 月商品贸易逆差环比扩大 130 亿美元至 1627 亿美元，远超市场预期。

rss · 华尔街见闻 · 12月29日 12:14

**「背景」** 11 月商品进口增加 65 亿美元至 3736 亿美元，其中资本品进口激增 90 亿美元，包含与 AI 建设相关的电子产品；商品出口则减少 66 亿美元至 2109 亿美元。高盛指出，这类进口在国民账户中计入减项，因此企业 AI 资本开支的增长不会等量转化为 GDP 增量，不过库存数据强于其此前假设，部分抵消了逆差扩大的拖累。

**标签**: `#US GDP`, `#Trade deficit`, `#AI capex`, `#Goldman Sachs`, `#Macro data`

---

<a id="item-finance-news-9"></a>
### [零跑完成百万辆年销目标，设轮值 CEO 并定下 2027 年 140 万辆目标](https://wallstreetcn.com/articles/3789139) ⭐️ 7.0/10

零跑汽车 12 月 28 日宣布完成 2026 年 100 万辆年度销量目标，同日首设轮值 CEO、调整 7 位核心高管分工，并定下 2027 年全球销量 140 万辆的目标。公司披露 2026 年三季度归母净利润约 4000 万元，较二季度的 6 亿元明显回落。

rss · 华尔街见闻 · 12月29日 11:10

**「背景」** 零跑 2015 年成立，按进入整车制造的时间算，用 11 年迈过年销百万辆，快于奇瑞的 25 年、吉利的 20 年和比亚迪的 19 年；创始人朱江明在 2026 年 9 月已表示要居安思危。

**「影响」** 零跑把 2027 年定为“智驾元年”，计划一季度起量产 LWM 世界模型并争取覆盖大部分车型，这意味着其平价主力车型将大面积搭载高阶辅助驾驶，而持续的研发与算力投入会进一步考验其偏薄的盈利空间。

**标签**: `#automakers`, `#electric vehicles`, `#company earnings`, `#corporate governance`, `#overseas expansion`

---

<a id="item-finance-news-10"></a>
### [平安人寿增持农业银行 H 股，持股比例升至 25.10%](https://wallstreetcn.com/articles/3789130) ⭐️ 7.0/10

根据港交所披露权益系统记录，平安人寿于 2026 年 12 月 22 日增持农业银行 H 股 7289.8 万股，每股均价 6.7906 港元，增持后单独持有的农行 H 股占该行 H 股股本的 25.10%。

rss · 华尔街见闻 · 12月29日 09:17

**「背景」** 平安人寿自 2025 年 2 月 17 日持股达到 5%后持续分批买入，成交均价从约 4.5 港元逐步升至 6.79 港元，持仓比例由 5%升至 25%；报道称，这类布局看重银行和保险 H 股相对稳定的分红，以匹配寿险资金的长期给付需求。

**标签**: `#insurance`, `#banking`, `#H-shares`, `#institutional holdings`, `#dividend investing`

---

<a id="item-finance-news-11"></a>
### [美国私募信贷基金赎回受限：Ares 约 7 亿美元请求顺延](https://wallstreetcn.com/articles/3789122) ⭐️ 7.0/10

Ares Management 旗下旗舰私募信贷基金 Ares Strategic Income Fund 第四季度赎回申请比例达 11.9%，超过 5%的季度赎回上限，约 7 亿美元赎回请求被顺延至下一季度；该基金已连续第四个季度限制赎回。

rss · 华尔街见闻 · 12月29日 08:05

**「背景」** 这类面向零售投资者的私募信贷基金通常按季度设置净资产值 5%的赎回上限，未获满足的申请不会自动结转，投资者需在下一季度重新提交。

**「影响」** 据 Robert A. Stanger 数据，非交易型 BDC 第三季度募资仅 15 亿美元，同比下降 87%，而同期派付金额达 56 亿美元，新增资金难以覆盖赎回与派付需求。

**标签**: `#private credit`, `#fund redemptions`, `#liquidity risk`, `#BDC valuations`, `#asset management`

---

<a id="item-finance-news-12"></a>
### [中国创新药出海创纪录：授权交易总额 1620 亿美元，首付款占全球 63%](https://wallstreetcn.com/articles/3789110) ⭐️ 7.0/10

据 Evaluate Pharma 数据，2026 年 1 月至 12 月中旬，跨国药企与中国药企达成的授权交易总额达 1620 亿美元，高于 2025 年的 1140 亿美元，中国在全球药物授权交易总价值中的占比由去年的 42%首次突破 50%；据 DealForma 统计，中国药企在全球授权交易首付款中的占比从 2020 年的 3%升至 63%。

rss · 华尔街见闻 · 12月29日 07:24

**「背景」** 授权交易中，跨国药企通常先支付首付款，取得早期药物在中国境外的独家商业化权益，后续再按监管或销售目标支付里程碑款项；今年 5 月，百时美施贵宝与恒瑞医药达成总价 152 亿美元、覆盖 13 个早期项目的协议，首付款 6 亿美元，辉瑞与信达生物签署总价最高 105 亿美元的协议，首付款 6.5 亿美元。

**「影响」** 特朗普政府拟以国家安全为由限制美国资本投资中国生物技术，部分美国本土药企正游说将限制扩大至药物授权交易；美国外交关系委员会研究员 Prashant Yadav 预计，未来六个月内交易不会降温，若政策明确转向，实质影响可能要到 2027 年下半年才会显现。

**标签**: `#biotech licensing`, `#China pharma`, `#cross-border M&A`, `#clinical trials`, `#drug regulation`

---

<a id="item-finance-news-13"></a>
### [摩尔线程发布 96GB 显存显卡 S180，并公布全国产化“庐山”工程与十万卡集群方案](https://wallstreetcn.com/articles/3789102) ⭐️ 7.0/10

12 月 29 日，摩尔线程在北京举行的 2026 MUSA 开发者大会上发布个人全功能显卡 MTT S180（96GB 显存、支持硬件光线追踪），同时公布覆盖设计、制造、封测到整机的全国产化“庐山”工程，以及基于液冷超节点 C256 的夸娥十万卡级智算集群方案。公司披露，今年前三季度营收 32.89 亿元，同比增长 319.15%，三季度单季扣非归母净利润转正。

rss · 华尔街见闻 · 12月29日 05:25

**「背景」** 23 天前，摩尔线程公告单体智算集群 2 万张 MTT S5000 完成批量交付并全部上架点亮；公司称“庐山”工程自 2023 年启动，此次公开了第一片国产晶圆。

**「影响」** 若“庐山”工程按公司所述推进，国产高端 GPU 的晶圆制造与封测环节将更多留在本土供应链，这关系到国内 AI 算力供给的长期稳定性。

**标签**: `#semiconductors`, `#AI compute`, `#China tech`, `#GPU`, `#supply chain`

---

<a id="item-finance-news-14"></a>
### [蚂蚁灵波完成 60 亿元 A 轮融资，投资方入股估值分三档](https://wallstreetcn.com/articles/3789101) ⭐️ 7.0/10

12 月 29 日，蚂蚁集团旗下具身智能公司蚂蚁灵波宣布完成 60 亿元 A 轮融资，超 20 家产业及财务投资机构参投，蚂蚁集团继续参投，资金将主要用于具身原生基础模型研发及商业化落地。据全天候科技独家获悉，本轮融资采取三轮同时签约的方式，对应估值分别为 100 亿元、150 亿元和 200 亿元，能提供产业资源的投资方有机会以较低估值入股；另据可靠消息，融资后估值仍超过 200 亿元。

rss · 华尔街见闻 · 12月29日 04:01

**「背景」** 蚂蚁灵波成立于 2024 年 12 月，聚焦具身智能基础模型研发，试图为不同形态的机器人打造通用“大脑”，今年已陆续推出空间感知模型 LingBot-Depth、视觉语言动作模型 LingBot-VLA 和世界模型 LingBot-World 等产品。

**「影响」** 对蚂蚁灵波而言，投资方的产业资源既关系到模型研发所需的真实场景数据，也关系到未来的商业化进程，例如其与物流装备厂商德马科技的合作中，由对方提供真实仓储作业数据并承担现场适配与真机验证。

**标签**: `#embodied AI`, `#venture financing`, `#Ant Group`, `#robotics`, `#valuation`

---

<a id="item-finance-news-15"></a>
### [巴克莱测算：Anthropic 每收 1 美元，算力开支将升至 1.17 美元](https://wallstreetcn.com/articles/3789090) ⭐️ 7.0/10

巴克莱测算，Anthropic 每收入 1 美元对应的算力开支将从今年四季度的 0.99 美元升至明年一季度的 1.17 美元，即算力成本将超过收入。该行同时指出，截至 9 月 30 日，公司承诺的算力与数据中心支出达 9009 亿美元，而锁定客户带来的未来收入仅 138 亿美元。

rss · 华尔街见闻 · 12月29日 04:00

**「背景」** Anthropic 今年前三季度营收 332 亿美元，其中按量计费占 263 亿美元，客户可随时停用；前五大客户合计约占营收四分之一。巴克莱维持增持评级，预计营收从今年 526 亿美元增至 2028 年 2753 亿美元，但现金消耗将持续至 2030 年。

**「影响」** 若算力开支持续快于收入增长，Anthropic 将需要更多外部融资来覆盖刚性采购承诺，而巴克莱预计其 IPO 后 1661 亿美元资金中 76%将在 2029 年底前耗尽。

**标签**: `#AI infrastructure`, `#Anthropic`, `#corporate finance`, `#compute costs`, `#AI competition`

---
{% endraw %}
