---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 135 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方仓库遭入侵，需核查 12 月 7 日后下载的集合](#item-tech-news-1) ⭐️ 8.0/10
2. [莫里斯蠕虫原始源码在 38 年后被找回](#item-tech-news-2) ⭐️ 7.0/10
3. [特朗普拒签《出口管制现代化法案》，但任其自动成法](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [古巴宣布与美国断交并进入全面战备，特朗普称可能追加打击](#item-finance-news-1) ⭐️ 9.0/10
2. [巴克莱测算：Anthropic 每收 1 美元算力支出将升至 1.17 美元](#item-finance-news-2) ⭐️ 8.0/10
3. [美国 11 月商品贸易逆差创历史新高，AI 相关进口成主要推手](#item-finance-news-3) ⭐️ 8.0/10
4. [美国私募信贷零售基金赎回压力缓和但未消退](#item-finance-news-4) ⭐️ 7.0/10
5. [中国创新药出海创纪录：拿走全球药物授权交易 63%的首付款](#item-finance-news-5) ⭐️ 7.0/10
6. [摩尔线程发布 96GB 显存显卡 S180，并公布全国产化“庐山”工程与十万卡集群方案](#item-finance-news-6) ⭐️ 7.0/10
7. [上海发布“模塑申城”实施方案，提出 2028 年人工智能产业规模超 8500 亿元](#item-finance-news-7) ⭐️ 7.0/10
8. [OpenAI 收入增速放缓，2027 年目标或现 440 亿美元缺口](#item-finance-news-8) ⭐️ 7.0/10
9. [Anthropic 据报直签 52 亿美元十年租约，Fluidstack 转向自建数据中心](#item-finance-news-9) ⭐️ 7.0/10
10. [七名 AI 研究员宣誓作证：OpenAI、Anthropic 被指为抢发模型削弱安全审查](#item-finance-news-10) ⭐️ 7.0/10
11. [美国战略石油储备连续四周创历史新低，EIA 预计明年下半年明显回升](#item-finance-news-11) ⭐️ 7.0/10
12. [日本央行 12 月纪要显示继续加息倾向，高盛预计明年 3 月再加息](#item-finance-news-12) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方仓库遭入侵，需核查 12 月 7 日后下载的集合](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方 Galaxy 仓库遭到入侵，安全公司 Lava 报告称攻击者利用一个零日漏洞攻陷了 Galaxy 的生产基础设施，入侵始于 2026 年 12 月 7 日。Lava 建议自 12 月 7 日起直接从 Galaxy 或经由镜像、缓存下载过集合的组织核查其完整性。目前公开信息对技术根因的披露有限，攻击者具体如何植入恶意内容尚待进一步确认。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是团队下载共享 Ansible 自动化代码（集合与角色）的公共仓库。据 Lava 称，攻击者利用一个此前未知的漏洞攻陷了 Galaxy 的生产基础设施，入侵始于 2026 年 12 月 7 日，Galaxy 于 12 月 26 日下线，Ansible 社区团队于 12 月 28 日确认了这起安全事件。StepSecurity 基于公开证据分析称，攻击者上传了在 Galaxy 服务器上运行并窃取凭据的集合，其中最后一次上传会查询 Galaxy 数据库以获取用户的 GitHub OAuth 令牌。

**「影响与应对」** StepSecurity 表示已恢复攻击者的上传内容，并核实了 1,026 个集合版本，其分析指出这些上传针对 Galaxy 凭据和用户的 GitHub OAuth 令牌。使用 Galaxy 的组织应核查自 12 月 7 日起下载的集合，并评估相关凭据是否暴露。

**「社区讨论」** 有评论者指出，组织应核查自 12 月 7 日起下载的集合，并分享了一份在 Ansible 论坛上说明如何查看已安装集合、版本、路径、来源和日期的帖子。另有评论者认为包管理器仓库目前风险最高，并提到 StepSecurity 基于公开信息所做的分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting ...</a></li>
<li><a href="https://cybersecuritynews.com/hackers-exploit-ansible-galaxy-zero-day/">Hackers Exploit Ansible Galaxy Zero-Day to Target Cloud Keys ...</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting ...</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#open-source`, `#security-incident`, `#devops`

---

<a id="item-tech-news-2"></a>
### [莫里斯蠕虫原始源码在 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

Stratosphere IPS 的一篇文章记述了莫里斯蠕虫（Morris Worm）原始源码在 38 年后的找回过程。据文章所述，找回的归档包约有 300 个文件，包括蠕虫的原始二进制文件、伯克利方面的反编译结果、加密文件、程序、文章和信件，以及六个版本的蠕虫源码，因为作者曾用 tar 备份自己的工作。文章还附有归档链接，但本次提供的材料没有给出源码的独立验证结果。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫由康奈尔大学研究生 Robert Tappan Morris 编写，于 1988 年 11 月 2 日从麻省理工学院网络释放，该事件导致了美国依据 1986 年《计算机欺诈与滥用法》作出的首例重罪定罪。此后 38 年间流传的所谓“源码”主要是对 1988 年二进制文件的反编译版本，而非原始源码。

**「影响」** 对安全研究者和计算史读者而言，这份归档提供了区分原始源码与流传多年的反编译版本的材料，可用于重新审视 1988 年事件的技术细节。评论者指出，归档中的约 300 个文件包含二进制、反编译结果和信件等多种内容，因此文件数量本身并不能说明源码的完整程度。

**「社区讨论」** 有评论者认为，文章提到的约 300 个文件并不等于源码文件数，其中还包括二进制、反编译结果和信件，并据此推测这份材料可能仍是另一种反编译版本。另有评论者指出，文章在列举联系过的 30 多名相关人员时没有提到 Robert Morris 本人，并批评文章行文冗长、带有明显的 AI 生成痕迹。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://github.com/dstadulis/morris_worm_source_code_release">Morris Worm Original Source Code (1988) — Historical Archive</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#malware`, `#source-code-recovery`, `#computing-history`, `#archives`

---

<a id="item-tech-news-3"></a>
### [特朗普拒签《出口管制现代化法案》，但任其自动成法](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act) ⭐️ 7.0/10

美国总统特朗普表示不会签署限制中国获取先进 AI 芯片的《2026 年出口管制现代化法案》，但会允许其自动成为法律。他在 Truth Social 上称该法案“方向错误”，并称其将“严重损害”美中关系。国会上周一致通过了该法案，其内容包括禁止向中国出售英伟达最先进的 Blackwell 芯片，并包含对特朗普政府提出要求的条款（原文在此处截断）。

rss · The Verge AI · 12月28日 15:13

**「背景」** 该法案是在 AI 芯片走私担忧加剧、以及英伟达 CEO 黄仁勋与一名被指为中国间谍的人士存在关系的报道之后推动通过的。据外部报道，该法案整合了 AI OVERWATCH Act、Chip Security Act 和 MATCH Act 等多项提案，参议院一致通过后众议院于 12 月 21 日跟进，并将对华及其他武器禁运国家实体的先进 AI 芯片转让和远程算力访问限制写入法律并加以扩大。

**「影响」** 由于总统未签署但未否决，法案仍将生效，向中国出售英伟达 Blackwell 芯片将被禁止，相关芯片厂商和出口商需要按新法调整对华销售与合规安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/United_States_New_Export_Controls_on_Advanced_Computing_and_Semiconductors_to_China">United States New Export Controls on Advanced... - Wikipedia</a></li>
<li><a href="https://www.sidley.com/en/insights/newsupdates/2026/12/congress-passes-new-ai-chip-export-controls-five-key-takeaways">Congress Passes New AI Chip Export Controls: Five Key ...</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#export controls`, `#US-China policy`, `#semiconductors`, `#AI regulation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [古巴宣布与美国断交并进入全面战备，特朗普称可能追加打击](https://wallstreetcn.com/articles/3789045) ⭐️ 9.0/10

据央视新闻和新华社报道，在美军 12 月 28 日凌晨袭击哈瓦那卡萨布兰卡地区一处军事商业设施后，古巴当天宣布与美国断绝外交关系，武装力量进入全面战备，并请求召开联合国大会和安全理事会紧急会议。古巴方面称袭击造成基础设施受损、一人受伤；美国总统特朗普同日称可能对古巴发动更多军事打击，并称目标是摧毁古巴的进攻性无人机和导弹项目。

rss · 华尔街见闻 · 12月28日 14:30

**「背景」** 美方称古巴的无人机项目对美国国家安全构成威胁，但古巴否认拥有用于攻击美国领土的进攻性武器，美国政府也尚未公开提供古巴存在迫在眉睫攻击威胁的证据；古巴外长罗德里格斯还否认双方在袭击前后进行过任何谈判，反驳了特朗普关于国务卿鲁比奥正与古巴官员对话的说法。

**「影响」** 美国国会民主党领袖舒默、杰弗里斯和参议院情报委员会候任主席沃纳要求特朗普政府说明动武依据、具体威胁及法律授权；美国驻古巴大使馆发布安全警报，要求美国公民留在所在地点，并自 12 月 28 日至 2027 年 1 月 1 日暂停常规领事服务。

**标签**: `#geopolitical risk`, `#US-Cuba relations`, `#military conflict`, `#diplomacy`, `#energy and trade`

---

<a id="item-finance-news-2"></a>
### [巴克莱测算：Anthropic 每收 1 美元算力支出将升至 1.17 美元](https://wallstreetcn.com/articles/3789090) ⭐️ 8.0/10

巴克莱测算，Anthropic 每收入 1 美元对应的算力开支将从今年四季度的 0.99 美元升至明年一季度的 1.17 美元，即算力成本增速快于收入增速。

rss · 华尔街见闻 · 12月29日 04:00

**「背景」** 截至 9 月 30 日，Anthropic 承诺的算力与数据中心支出达 9009 亿美元，其中约 1860 亿美元可终止或取决于融资、许可等先决条件，而同期已锁定客户带来的未来收入仅 138 亿美元；公司今年前三季度营收 332 亿美元，其中 263 亿美元为可随时停用的按量计费。

**「影响」** 巴克莱预计公司现金消耗将持续至 2030 年，若 AI 需求放缓，Anthropic 可能面临产能过剩，其融资与商业模式风险将波及为其提供算力和数据中心容量的供应商。

**标签**: `#AI`, `#Anthropic`, `#cloud-computing`, `#corporate-finance`, `#competition`

---

<a id="item-finance-news-3"></a>
### [美国 11 月商品贸易逆差创历史新高，AI 相关进口成主要推手](https://wallstreetcn.com/articles/3789065) ⭐️ 8.0/10

美国人口普查局 12 月 28 日公布的初步数据显示，11 月美国商品贸易逆差环比扩大 130 亿美元、增幅 8.7%，至创纪录的 1627 亿美元，连续第五个月扩大，较去年同期的 868 亿美元接近翻倍。当月资本品进口同比激增近 77%，贡献了商品进口增量的近八成，报道将这一增长主要归因于 AI 基础设施建设热潮。

rss · 华尔街见闻 · 12月28日 20:48

**「背景」** 2025 年 3 月，美国企业为赶在特朗普宣布大规模加征关税前完成进口而提前囤货，曾推动商品贸易逆差创下当时的历史纪录，但这一现象在随后一个月迅速逆转；报道称，此次逆差创纪录的背景与当时不同。

**「影响」** 在 GDP 核算中，企业购入的进口 AI 硬件会计入投资，同时通过净出口项扣除，因此进口设备占比上升会削弱 AI 资本开支对美国国内产出的拉动；亚特兰大联储 GDPNow 模型在数据公布前预计，四季度实际 GDP 环比折年增速将从三季度的 4.3%降至 0.8%，其中净出口预计拖累 2.38 个百分点。

**标签**: `#US trade deficit`, `#AI capital spending`, `#US GDP outlook`, `#imports and exports`, `#macroeconomic data`

---

<a id="item-finance-news-4"></a>
### [美国私募信贷零售基金赎回压力缓和但未消退](https://wallstreetcn.com/articles/3789122) ⭐️ 7.0/10

据彭博汇总，已公布第四季度结果的 15 只美国私募信贷零售基金中，有 6 只触及 5%的季度赎回上限，其中 Cliffwater 约 15%、Apollo 为 13.3%、Ares 为 11.9%；Ares 旗下旗舰基金 Ares Strategic Income Fund（ASIF）第四季度赎回申请比例为 11.9%，约 7 亿美元赎回请求被顺延至下一季度，部分投资者连续申请近一年仍未收回全部本金。

rss · 华尔街见闻 · 12月29日 08:05

**「背景」** 这类基金通常按管理人计算的净资产值接受赎回，并设有每季度 5%的赎回上限；未获满足的申请不会自动结转，投资者需在下一季度重新提交。

**「影响」** 据 Robert A. Stanger 数据，非交易型 BDC 第三季度募资仅 15 亿美元，同比下降 87%，同期派付金额达 56 亿美元，新增资金难以覆盖赎回与派付需求，基金需依靠贷款偿还、信贷额度和出售资产应对。

**标签**: `#private credit`, `#fund redemptions`, `#liquidity risk`, `#BDC`, `#asset management`

---

<a id="item-finance-news-5"></a>
### [中国创新药出海创纪录：拿走全球药物授权交易 63%的首付款](https://wallstreetcn.com/articles/3789110) ⭐️ 7.0/10

据 Evaluate Pharma 数据，2026 年 1 月至 12 月中旬，跨国药企与中国药企达成的授权交易总额达 1620 亿美元，较 2025 年的 1140 亿美元增长，中国在全球药物授权交易总价值中的占比由去年的 42%首次突破 50%；DealForma 统计显示，中国药企在全球授权交易首付款中的占比已从 2020 年的 3%升至 63%。

rss · 华尔街见闻 · 12月29日 07:24

**「背景」** 这类授权交易中，跨国药企通常先支付首付款，取得早期药物在中国境外的独家商业化权益，后续达成监管或销售目标再支付里程碑款项；Citeline 统计显示，全球超过一半的肿瘤临床试验在中国开展，中国还承载了全球 47%的心血管疾病与自身免疫疾病临床研究。

**「潜在影响」** 特朗普政府拟以国家安全为由限制美国资本投资中国生物技术，部分美国本土药企正游说将限制扩大至药物授权交易；美国外交关系委员会研究员 Prashant Yadav 预计未来六个月内交易不会降温，若政策明确转向，实质影响可能在 2027 年下半年显现。

**标签**: `#biotech licensing`, `#China pharma`, `#M&A/deal activity`, `#clinical trials`, `#US-China policy risk`

---

<a id="item-finance-news-6"></a>
### [摩尔线程发布 96GB 显存显卡 S180，并公布全国产化“庐山”工程与十万卡集群方案](https://wallstreetcn.com/articles/3789102) ⭐️ 7.0/10

12 月 29 日，摩尔线程在北京举行的 2026 MUSA 开发者大会上发布全国产化“庐山”工程，并推出包括 96GB 显存显卡 MTT S180、旗舰 GPU MTT S6000 和夸娥十万卡级智算集群方案在内的 10 余款产品。公司披露，今年前三季度营收 32.89 亿元，同比增长 319.15%。

rss · 华尔街见闻 · 12月29日 05:25

**「背景」** 据公司披露，“庐山”工程于 2023 年启动，覆盖芯片设计、晶圆制造、封装测试到整机与集群的全链条，此次公开了第一片国产晶圆；23 天前，公司刚公告 2 万张 MTT S5000 的单体智算集群完成批量交付。

**「影响」** 若“庐山”工程按公司所述推进，国产高端 GPU 的晶圆制造与封测环节将更多留在本土供应链，这关系到国内 AI 算力采购方长期获取高端 GPU 的供给稳定性。

**标签**: `#semiconductors`, `#AI compute`, `#GPU`, `#China tech supply chain`, `#corporate earnings`

---

<a id="item-finance-news-7"></a>
### [上海发布“模塑申城”实施方案，提出 2028 年人工智能产业规模超 8500 亿元](https://wallstreetcn.com/articles/3789099) ⭐️ 7.0/10

上海市人民政府办公厅印发《上海市关于深入推进“模塑申城”加快智能经济发展的实施方案》，提出到 2028 年带动人工智能产业规模超 8500 亿元，并实施前沿模型“攀峰”计划，攻关十万亿参数级基础模型。

rss · 华尔街见闻 · 12月29日 03:38

**「背景」** 该方案为落实国务院《关于深入实施“人工智能+”行动的意见》而制定，同时提出到 2028 年重点领域智能体应用普及率达到 85%、推动 2 万台具身智能机器人实景应用、孵化人工智能相关创新企业 3000 家以上，并加大算力券、模型券等政策支持力度。

**「影响」** 上述目标均为规划性指标而非已实现结果，若落地，将影响上海本地人工智能企业、算力与语料服务商以及智能制造、医疗康养、商业零售等应用领域的参与者。

**标签**: `#AI policy`, `#China`, `#Shanghai`, `#industrial policy`, `#foundation models`

---

<a id="item-finance-news-8"></a>
### [OpenAI 收入增速放缓，2027 年目标或现 440 亿美元缺口](https://wallstreetcn.com/articles/3789076) ⭐️ 7.0/10

据《金融时报》和《华尔街日报》报道，OpenAI 曾向投资者承诺 2027 年实现约 1050 亿美元营收，但截至 11 月底年化收入为 500 亿美元、11 月月度增速仅约 3%，若维持这一增速，明年收入将比承诺少约 440 亿美元，这引发投资者对其 1 万亿美元 IPO 估值的担忧。

rss · 华尔街见闻 · 12月29日 00:13

**「背景」** 要实现 2027 年目标，OpenAI 需连续 12 个月保持约 11%的月度环比增长；而据《金融时报》披露，其第三季度现金消耗达 135 亿美元，The Information 测算 2027 年算力支出预计达 900 亿美元或更高。

**「市场影响」** 受相关消息和算法交易抛售影响，软银周一在东京市场股价下跌 2.3%，日经指数跌破 60000 点，标普 500 指数下跌 0.4%；高盛分析师 Naoko Inoue 向客户指出，市场对 OpenAI 利空消息的敏感度正在上升。

**标签**: `#OpenAI`, `#AI financing`, `#IPO valuation`, `#revenue growth`, `#market risk`

---

<a id="item-finance-news-9"></a>
### [Anthropic 据报直签 52 亿美元十年租约，Fluidstack 转向自建数据中心](https://wallstreetcn.com/articles/3789074) ⭐️ 7.0/10

据 The Information 周一报道，Anthropic 已与美国数据中心开发商 Cipher Digital 达成协议，将在 Fluidstack 现有十年租约到期后，直接承租其位于得克萨斯州的 Barber Lake 数据中心；Cipher 此前披露的文件显示，这份新增的十年租约预计带来约 52 亿美元合同收入。

rss · 华尔街见闻 · 12月28日 22:35

**「背景」** Cipher 今年 9 月宣布将 Barber Lake 的合同租期从 10 年延长至 20 年、项目合同总收入由 38 亿美元增至超过 90 亿美元，当时仅称新增十年租约的承租方是一家“头部 AI 实验室”。据 The Information 报道，Fluidstack 参与管理的该项目此前未按期完成部分建设目标，成本预计上升 36%、额外支出接近 10 亿美元，Cipher 因此需筹集更多资金。

**「影响」** 若这一模式延续，依靠租入数据中心、部署设备再向 AI 实验室出租算力的中间商将面临大客户直接与业主签约的挤压，Fluidstack 已转向在印第安纳州、得克萨斯州和弗吉尼亚州自建数据中心。

**标签**: `#AI infrastructure`, `#data centers`, `#Anthropic`, `#Fluidstack`, `#lease contracts`

---

<a id="item-finance-news-10"></a>
### [七名 AI 研究员宣誓作证：OpenAI、Anthropic 被指为抢发模型削弱安全审查](https://wallstreetcn.com/articles/3789069) ⭐️ 7.0/10

据路透社 12 月 28 日报道，美国四个州本月向法院提交了七名现任或今年已离职的 AI 研究人员的宣誓证词，指称 OpenAI、Anthropic 和 Meta 为加快模型发布而免除或削弱安全审查。罗得岛州、肯塔基州、新罕布什尔州和新墨西哥州正寻求法院禁令，要求在独立审查确认安全之前，禁止涉诉企业开发或发布更先进的 AI 模型。

rss · 华尔街见闻 · 12月28日 21:49

**「背景」** 这四州于 12 月对上述公司提起诉讼，指控其违反公共妨害法律并从事高度危险活动；这些研究人员此前均收到各州总检察长发出的民事调查要求，即监管机构在民事调查中可强制相关人员提供信息的行政传票。OpenAI 和 Anthropic 均否认有关无视安全隐患、仓促发布模型或未妥善回应内部批评的指控，路透社表示无法独立核实研究人员所述情况的准确性。

**「潜在影响」** 若法院支持禁令申请，涉诉企业推进更先进模型的研发和商业化部署将需先通过正式的外部安全审查，司法程序可能直接影响前沿 AI 企业的技术迭代和产品发布节奏。

**标签**: `#AI regulation`, `#OpenAI`, `#Anthropic`, `#litigation`, `#AI safety`

---

<a id="item-finance-news-11"></a>
### [美国战略石油储备连续四周创历史新低，EIA 预计明年下半年明显回升](https://wallstreetcn.com/articles/3789067) ⭐️ 7.0/10

美国能源部数据显示，截至 12 月 25 日当周，美国战略石油储备原油库存减少约 370 万桶至 2.557 亿桶，创 1982 年有周度统计记录以来最低，且为连续第四周刷新纪录。美国能源信息署（EIA）预计，该储备将在 2027 年一季度末进一步降至 2.414 亿桶，二季度末维持这一水平，直到下半年才明显回升。

rss · 华尔街见闻 · 12月28日 21:13

**「背景」** 自今年 2 月底伊朗战争爆发以来，美国战略石油储备已累计减少近 1.6 亿桶，降幅超过 38%；为缓解战争引发的全球石油供应冲击，美国此前承诺释放 1.72 亿桶战略储备，目前仍有约 1300 万桶尚未交付。

**「影响」** 库存已逼近 2.524 亿桶的法定门槛，该门槛限制总统在供应短缺但未达严重中断时批准有限放储的规模，但据 OilPrice 报道，这不影响当前正在执行的原油出借计划，也不妨碍严重供应中断时的紧急放储。

**标签**: `#oil`, `#strategic petroleum reserve`, `#energy policy`, `#EIA`, `#commodities`

---

<a id="item-finance-news-12"></a>
### [日本央行 12 月纪要显示继续加息倾向，高盛预计明年 3 月再加息](https://wallstreetcn.com/articles/3789053) ⭐️ 7.0/10

日本央行 12 月 28 日公布的 12 月货币政策会议意见摘要显示，在将政策利率上调至 1.50%后，仍有多条意见支持继续加息，理由包括日元贬值风险较高和金融环境依然宽松。高盛经济学家 Tomohiro Ota 同日发布的报告认为，摘要支持继续加息，高盛维持日本央行将在 2027 年 3 月再次加息的预测。

rss · 华尔街见闻 · 12月28日 12:06

**「背景」** 该次会议将政策利率上调至 1.50%，摘要中关于金融环境仍宽松的判断与 10 月会议一致，并指出中长期通胀预期约为 2%。

**「影响」** 摘要同时显示，在利率已升至一定水平后，多条意见主张根据经济和物价形势灵活决策，因此日元走势与通胀数据将成为投资者判断后续利率路径的主要线索。

**标签**: `#Bank of Japan`, `#monetary policy`, `#interest rates`, `#inflation`, `#yen`

---
{% endraw %}
