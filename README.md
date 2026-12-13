# AI News Daily

An auto-generated daily digest of what's happening in AI: model & product releases, open-source projects, research papers, company moves, policy & safety, opinion, and protocols / interoperability.

Every item carries a **primary-source link**, a short summary, an **original-language tag**, and a transparent **0–100 importance score** (rules are public — see [Scoring](#scoring) below). Summaries are written in Chinese first and machine-translated to English; both are kept.

- 🌐 Web version (today): https://ainews.maysuns.uk/digest.html
- 📅 Archive: one file per day in [`archive/`](archive/)
- 🤖 Collection: Anthropic Claude's native web-search tool, run automatically at 03:00 (UTC+9)
- 👤 By: https://maysuns.uk

> Fully auto-generated. It only compiles public news links and short summaries — it does not reproduce article bodies. The score reflects "importance to a reader who follows AI", not a rating of the outlet's credibility.

_（中文说明：每天自动整理 AI 领域的最新发展，每条附一手来源链接、摘要、原文语言标注和 0–100 透明评分。摘要先用中文写、再机器翻译成英文，两种语言都保留。网页版见 https://ainews.maysuns.uk/digest.html ，历史存档在 archive/ 目录。）_

---

## Latest (2026-12-13)

> Auto-compiled daily by [PJ09](https://ainews.maysuns.uk/) via web search + a custom score. Batch time 2026-12-13T23:04:56.000Z. 24 item(s). English is machine-translated from the Chinese summary; the original Chinese is in each item's collapsible block.

### ⭐ [Build more, keep it yours with Lumo Code and API](https://proton.me/blog/lumo-code-api)

`score 75` · Model & product releases · 🇬🇧 English · via Proton

Proton released the open source programming assistant Lumo Code and API on December 10, which supports macOS/Windows/Linux and can read AGENTS.md/CLAUDE.md. Focusing on privacy, the Lumo Lite API price is $0.25 per million tokens for input and $1 for output.

<details><summary>中文摘要</summary>

Proton 于 12 月 10 日发布开源编程助手 Lumo Code 和 API，支持 macOS/Windows/Linux，可读取 AGENTS.md/CLAUDE.md。主打隐私，Lumo Lite API 价格为每百万 token 输入 0.25 美元、输出 1 美元。

</details>

---

### ⭐ [AI agent Instinct rolls out its own app ahead of WhatsApp removal](https://finance.yahoo.com/technology/ai/articles/ai-agent-instinct-rolls-own-074120503.html)

`score 75` · Company moves · 🇬🇧 English · via TechCrunch (Yahoo Finance)

Meta has banned general-purpose third-party AI assistants from using WhatsApp since December 14, so Instinct has released independent apps (except in Europe, Brazil, and Türkiye due to regulatory intervention). The article quoted Sensor Tower data saying that Meta’s own Muse has more than 35 million downloads and 6.9 million daily users.

<details><summary>中文摘要</summary>

Meta 自 12 月 14 日起禁止通用型第三方 AI 助手使用 WhatsApp，Instinct 因此发布独立 App（欧洲、巴西、土耳其因监管介入除外）。文中引 Sensor Tower 数据称 Meta 自家 Muse 下载超 3500 万、日活 690 万。

</details>

---

### ⭐ [Bienenelfe-Mini: A Capable MoE for Research](https://aleph-alpha.com/en/blog/bienenelfe-mini/)

`score 70` · Open-source projects · 🇬🇧 English · via Aleph Alpha

Aleph Alpha releases the open source MoE model Bienenelfe-Mini for research (total parameters 11.9 billion, activation 650 million). The weights are placed on the Hugging Face using Apache 2.0, and can be run on a single GPU (the default version requires about 12GB).

<details><summary>中文摘要</summary>

Aleph Alpha 发布开源研究用 MoE 模型 Bienenelfe-Mini（总参数 119 亿、激活 6.5 亿），权重以 Apache 2.0 放在 Hugging Face，单张 GPU 即可运行（默认版本约需 12GB）。

</details>

---

### ⭐ [AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading Through 385 Repositories](https://www.air.security/blog-posts/ai-hulud)

`score 70` · Policy & safety · 🇬🇧 English · via AIR Security

Security company AIR said that there is a malicious activity that implants AI agent configuration files into GitHub repositories. When opening the repository with Claude Code, Gemini CLI or Cursor, a credential stealer will be run. As of December 10, more than 400 repositories have been affected. It is recommended to check if there is a startup hook running node .github/setup.js in the settings.json of .claude/.gemini.

<details><summary>中文摘要</summary>

安全公司 AIR 称有恶意活动向 GitHub 仓库植入 AI 代理配置文件，用 Claude Code、Gemini CLI 或 Cursor 打开仓库时会运行凭据窃取器，截至 12 月 10 日波及 400 多个仓库。建议检查 .claude/.gemini 的 settings.json 中是否有运行 node .github/setup.js 的启动钩子。

</details>

---

### ⭐ [Persistent reasoning (OpenAI API guide)](https://developers.openai.com/api/docs/guides/persistent-reasoning)

`score 60` · Model & product releases · 🇬🇧 English · via OpenAI

OpenAI has launched API documentation for the Persistent inference mode launched with GPT-6.3 Astra, which supports continuous inference for up to 24 hours and is oriented to long-running agent tasks (according to the summary page description, the original text has not been verified one by one).

<details><summary>中文摘要</summary>

OpenAI 为随 GPT-6.3 Astra 推出的 Persistent 推理模式上线 API 文档，支持最长 24 小时的持续推理，面向长时间运行的代理任务（依据汇总页描述，未逐条核实原文）。

</details>

---

### ⭐ [AI Agents News Brief: December 7, 2026 (Google releases A2UI 1.0)](https://aiagentsdirectory.com/news/ai-agents-news-brief-december-7-2026)

`score 60` · Protocols & interoperability · 🇬🇧 English · via AI Agents Directory

The summary reports that Google has released A2UI 1.0, an open protocol that allows AI agents to return interactive interfaces. Entering 1.0 means that developers can have more stable access (secondary summary source).

<details><summary>中文摘要</summary>

汇总报道称 Google 发布 A2UI 1.0，这是让 AI 代理返回可交互界面的开放协议，进入 1.0 意味着开发者可以更稳定地接入（二手汇总来源）。

</details>

---

### ⭐ [Federal politics live: PM meets with OpenAI chief during trip to the US](https://www.abc.net.au/news/2026-12-14/federal-politics-live-blog-albanese-openai-meeting/107495226)

`score 60` · Policy & safety · 🇬🇧 English · via ABC News

Australian Prime Minister Albanese meets with AI company leaders during the G20 in Miami over a recent wave of cyberattacks. OpenAI's Altman reportedly said he found no evidence of his own model's involvement in the incidents he reviewed.

<details><summary>中文摘要</summary>

澳大利亚总理 Albanese 在迈阿密 G20 期间就近期一波网络攻击约见 AI 公司负责人。据报道 OpenAI 的 Altman 表示在其核查的事件中未发现自家模型参与的证据。

</details>

---

### [GPT-6.3 Astra Trails Older OpenAI Models and Cheaper Rivals on the DualEntry Accounting AI Benchmark](https://www.businesswire.com/news/home/20261213146891/en/OpenAIs-New-Flagship-GPT-6.3-Astra-Trails-Older-OpenAI-Models-and-Cheaper-Rivals-on-the-DualEntry-Accounting-AI-Benchmark)

`score 55` · Research & papers · 🇬🇧 English · via BusinessWire (DualEntry)

Accounting software company DualEntry's own benchmark showed a GPT-6.3 Astra score of 79.2%, lower than several earlier OpenAI models and cheaper competitors, suggesting the new flagship doesn't lead in all professional tasks (manufacturer press release).

<details><summary>中文摘要</summary>

会计软件公司 DualEntry 的自家基准显示 GPT-6.3 Astra 得分 79.2%，低于多个更早的 OpenAI 模型和更便宜的竞品，提示新旗舰并非在所有专业任务上领先（厂商新闻稿）。

</details>

---

### [Nvidia's Nanolize uses AI agents to rebuild bloated codebases from scratch](https://the-decoder.com/nvidias-nanolize-uses-ai-agents-to-rebuild-bloated-codebases-from-scratch)

`score 55` · Research & papers · 🇬🇧 English · via The Decoder

Nvidia released Nanolize, which allows AI agents to rewrite bloated code bases from scratch, reporting an average code reduction of 45%–59%; agents who write code are isolated from agents who design and test.

<details><summary>中文摘要</summary>

Nvidia 发布 Nanolize，让 AI 代理从头重写臃肿代码库，报道称代码量平均减少 45%–59%；写代码的代理与设计测试的代理相互隔离。

</details>

---

### [SpaceX Stock (SPCX) Rises Amid Legal Threat from NYT](https://www.tipranks.com/news/spacex-stock-spcx-rises-amid-legal-threat-from-nyt-heres-why)

`score 55` · Policy & safety · 🇬🇧 English · via TipRanks

The New York Times sued SpaceX's AI unit in federal court in San Francisco, accusing Grok of using millions of its articles to train and claiming billions of dollars; SpaceX's stock price still rose after the news was announced.

<details><summary>中文摘要</summary>

《纽约时报》在旧金山联邦法院起诉 SpaceX 旗下 AI 部门，指控 Grok 用其数百万篇文章训练并索赔数十亿美元；消息公布后 SpaceX 股价仍上涨。

</details>

---

### [Sen. John Kennedy says more Trump administration officials may be asked to testify about Nvidia scandal](https://www.nbcnews.com/politics/congress/john-kennedy-trump-administration-officials-testify-nvidia-chips-rcna614201)

`score 45` · Policy & safety · 🇬🇧 English · via NBC News

Senator Kennedy said the Senate Banking Committee may further request testimony from Treasury and State Department officials on the Nvidia incident; Commerce Secretary Lutnick is expected to appear before the committee on December 17.

<details><summary>中文摘要</summary>

参议员 Kennedy 称参议院银行委员会可能进一步要求财政部和国务院官员就 Nvidia 事件作证；商务部长 Lutnick 预计 12 月 17 日出席该委员会。

</details>

---

### [The quiet DC outfit that helped crack open Megaspeed says it's 'just the tip of the iceberg'](https://techcrunch.com/2026/12/13/the-quiet-dc-outfit-that-helped-crack-open-megaspeed-says-its-just-the-tip-of-the-iceberg/)

`score 45` · Policy & safety · 🇬🇧 English · via TechCrunch

C4ADS, a think tank involved in uncovering the Megaspeed chip case, said the case was just the tip of the iceberg. The report mentioned that Megaspeed imported $4.6 billion worth of Nvidia products from 2022 to 2025 (it did not identify that all of these chips went to China).

<details><summary>中文摘要</summary>

参与揭开 Megaspeed 芯片案的智库 C4ADS 称该案只是冰山一角，报告提到 Megaspeed 2022–2025 年进口了价值 46 亿美元的 Nvidia 产品（并未认定这些芯片都流向中国）。

</details>

---

### [[经济] AI Bust Threat Gets Xi's Attention as China Faces Off Against US](https://www.bloomberg.com/news/articles/2026-12-13/ai-bust-threat-gets-xi-s-attention-as-china-faces-off-against-us)

`score 45` · Company moves · 🇬🇧 English · via Bloomberg

Bloomberg reports that Xi Jinping has warned about the risk of an AI investment bubble, and that Chinese companies plan to invest about $343 billion in building AI infrastructure by 2030 (Text content pays for the summary page).

<details><summary>中文摘要</summary>

彭博报道习近平对 AI 投资泡沫风险发出警示，而中国企业计划到 2030 年投入约 3430 亿美元建设 AI 基础设施（正文付费，依据汇总页描述）。

</details>

---

### [OpenAI and Anthropic Hand Early AI Models to Calif, a Startup That Breaks iPhones and Macs](https://finance.biggo.com/news/8244ed41-2af1-431e-9cee-1947087a0ffa)

`score 45` · Policy & safety · 🇬🇧 English · via BigGo Finance

Security startup Calif became the first team to externally test unreleased cybersecurity models from OpenAI and Anthropic, and in doing so discovered vulnerabilities in iPhone, WeChat, and Java-related software (secondary reports).

<details><summary>中文摘要</summary>

安全初创公司 Calif 成为首个外部测试 OpenAI 和 Anthropic 未发布网络安全模型的团队，并借此发现了 iPhone、微信、Java 相关软件中的漏洞（二手报道）。

</details>

---

### [Potential boon for AI firms: funding bill would give Trump control over US Copyright Office](https://www.reuters.com/legal/litigation/potential-boon-ai-firms-funding-bill-would-give-trump-control-over-us-copyright-2026-12-11/)

`score 45` · Policy & safety · 🇬🇧 English · via Reuters

A temporary appropriation bill in the United States intends to allow the president to appoint the director of the Copyright Office. Reports believe that this may affect the direction of AI training copyright policy and be beneficial to AI companies (the original text cannot be opened, according to the summary page description).

<details><summary>中文摘要</summary>

美国一项临时拨款法案拟让总统任命版权局局长，报道认为这可能影响 AI 训练版权政策走向、对 AI 公司有利（未能打开原文，依据汇总页描述）。

</details>

---

### [Cloudflare launches Clef 2 decision model on Workers AI](https://aiweekly.co/alerts/cloudflare-launches-clef-2-qwen4-decision-model-on-workers-ai)

`score 45` · Model & product releases · 🇬🇧 English · via AI Weekly

Cloudflare released the decision-making model Clef 2 on Workers AI, which returns probabilities for a given candidate answer instead of generating text, and is suitable for classification and routing judgments.

<details><summary>中文摘要</summary>

Cloudflare 在 Workers AI 上发布决策模型 Clef 2，对给定候选答案返回概率而不是生成文本，适合做分类、路由类判断。

</details>

---

### [[经济] BoJ Tankan preview: three things to watch before Friday's expected hike to 1.5%](https://investinglive.com/central-banks/boj-tankan-preview-three-things-to-watch-before-friday-s-expected-hike-to-1-5/)

`score 45` · Company moves · 🇬🇧 English · via investingLive

The Bank of Japan Tankan is scheduled to be released at 8:50 (Tokyo time) on December 14. The market expects the large-scale manufacturing index to rise from +24 to +26; the Bank of Japan’s December 17-18 meeting is generally expected to raise interest rates to 1.5%. The data had not yet been released at the time of this crawl.

<details><summary>中文摘要</summary>

日银短观定于 12 月 14 日 8:50（东京时间）公布，市场预期大型制造业指数从 +24 升至 +26；日银 12 月 17–18 日会议普遍预计加息至 1.5%。本次抓取时数据尚未公布。

</details>

---

### [[经济] US Stock Market Today: Nasdaq Jumps 1% as Nvidia and Broadcom Rally, Dow Falls](https://stocksdownunder.com/us-stock-market-today-nasdaq-rebound-dow-falls/)

`score 45` · Company moves · 🇬🇧 English · via Stocks Down Under

Last Friday (December 11), the U.S. stock market Nasdaq rebounded by about 1.1%. Broadcom rose by about 8% and Nvidia rose by about 2%. However, the Nasdaq still fell by about 2.5% for the whole week.

<details><summary>中文摘要</summary>

上周五（12 月 11 日）美股纳指反弹约 1.1%，博通上涨约 8%、Nvidia 上涨约 2%，但全周纳指仍下跌约 2.5%。

</details>

---

### [Mistral and Morocco Release Open-Source AI Model That Transcribes Darija in Real Time](https://iafrica.com/mistral-and-morocco-release-open-source-ai-model-that-transcribes-darija-in-real-time/)

`score 40` · Open-source projects · 🇬🇧 English · via iAfrica

Mistral and the Moroccan open source Arabic real-time speech transcription model Voxtral Mini 4B Realtime Arabic (4.4 billion parameters, about half a second delay, Apache 2.0), covering the Moroccan dialect Darija.

<details><summary>中文摘要</summary>

Mistral 与摩洛哥开源阿拉伯语实时语音转写模型 Voxtral Mini 4B Realtime Arabic（44 亿参数、延迟约半秒、Apache 2.0），覆盖摩洛哥方言 Darija。

</details>

---

### [41% of companies let AI agents approve major decisions. Only 6% can reliably catch and undo mistakes](https://fortune.com/2026/12/11/ai-agents-ey-survey-near-misses-controls/)

`score 40` · Research & papers · 🇬🇧 English · via Fortune

An EY survey of 1,754 executives showed that 41% of companies let AI agents make or approve important decisions, but only 6% had a control chain to monitor and revoke agent operations; 99% had experienced agent problems or near misses in the past year.

<details><summary>中文摘要</summary>

EY 对 1754 名高管的调查显示，41% 的公司让 AI 代理做或批准重要决策，但只有 6% 具备监控并撤销代理操作的控制链；99% 过去一年遇到过代理问题或险情。

</details>

---

### [OpenAI, Google, and Anthropic rely on the same small group of data suppliers, study finds](https://the-decoder.com/openai-google-and-anthropic-rely-on-the-same-small-group-of-data-suppliers-study-finds/)

`score 40` · Research & papers · 🇬🇧 English · via The Decoder

An arXiv study combed through 1,950 data supply relationships among 1,386 companies and found that major laboratories rely on the same few suppliers, with Scale AI and Mercor being the largest single points of risk.

<details><summary>中文摘要</summary>

一项 arXiv 研究梳理 1386 家公司间的 1950 条数据供应关系，发现各大实验室依赖相同的少数供应商，Scale AI 和 Mercor 是最大的单点风险。

</details>

---

### [Anthropic's Dario Amodei on 60 Minutes](https://www.cbsnews.com/news/anthropics-dario-amodei-claude-60-minutes-preview/)

`score 40` · Opinion & commentary · 🇬🇧 English · via CBS News

CBS "60 Minutes" previews an exclusive interview with Anthropic CEO Amodei: He said he would consult Claude on company decisions, but he did not want Claude to be trained to deprive people of their independent judgment.

<details><summary>中文摘要</summary>

CBS《60 分钟》预告 Anthropic CEO Amodei 的专访：他称自己会就公司决策征询 Claude，但不希望 Claude 被训练得剥夺人的自主判断。

</details>

---

### [Era of globalism is over, Vance to tell CEOs ahead of G20](https://www.usnews.com/news/world/articles/2026-12-12/era-of-globalism-is-over-vance-to-tell-ceos-ahead-of-g20)

`score 30` · Company moves · 🇬🇧 English · via US News

On the eve of the G20, US Vice President Vance asked the CEOs present to let employees share the productivity benefits brought by AI (original crawl timeout, according to the summary page description).

<details><summary>中文摘要</summary>

G20 前夕，美国副总统 Vance 要求到场 CEO 们让员工分享 AI 带来的生产率收益（原文抓取超时，依据汇总页描述）。

</details>

---

### [25,000 Kaiser nurses plan short strike over AI](https://www.spokesman.com/stories/2026/dec/12/25000-kaiser-nurses-plan-short-strike-over-ai/)

`score 25` · Company moves · 🇬🇧 English · via The Spokesman-Review

About 25,000 Kaiser nurses plan to strike for two days on December 21 and 22, with the union saying labor negotiations broke down over the hospital's use of AI in nursing care, a case of large-scale labor conflict triggered by AI.

<details><summary>中文摘要</summary>

约 2.5 万名 Kaiser 护士计划 12 月 21–22 日罢工两天，工会称劳资谈判因院方在护理中使用 AI 的问题破裂，是 AI 引发大规模劳资冲突的案例。

</details>


---

## Scoring

Each item accumulates from 0:

1. **Source tier**: official primary source (AI company blog / announcement / paper) +40; major tech media (TechCrunch / The Verge / VentureBeat, etc.) +25; other (secondary reposts / forum threads) +10
2. **Category event weight**: a per-category cap, split into "major / normal" within a category (e.g. "model & product releases" major +45; "opinion & commentary" capped at +15)
3. **Keyword hits**: title or summary contains "released / open-source / funding / incident", etc. +15

Capped at 100 per item; **≥60 is flagged ⭐**. Full rationale (journalism's primary/secondary/tertiary source tiers + NewsGuard's 0–100/60 threshold + OpenSSF weighted-signal scoring) is below.

---

## Archive (last 30 days)

- [2026-12-13](archive/2026-12-13.md)
- [2026-12-12](archive/2026-12-12.md)
- [2026-12-11](archive/2026-12-11.md)
- [2026-12-10](archive/2026-12-10.md)
- [2026-12-09](archive/2026-12-09.md)
- [2026-12-08](archive/2026-12-08.md)
- [2026-12-07](archive/2026-12-07.md)
- [2026-12-06](archive/2026-12-06.md)
- [2026-12-05](archive/2026-12-05.md)
- [2026-12-04](archive/2026-12-04.md)
- [2026-12-03](archive/2026-12-03.md)
- [2026-12-02](archive/2026-12-02.md)
- [2026-12-01](archive/2026-12-01.md)
- [2026-11-30](archive/2026-11-30.md)
- [2026-11-29](archive/2026-11-29.md)
- [2026-11-28](archive/2026-11-28.md)
- [2026-11-27](archive/2026-11-27.md)
- [2026-11-26](archive/2026-11-26.md)
- [2026-11-25](archive/2026-11-25.md)
- [2026-11-24](archive/2026-11-24.md)
- [2026-11-23](archive/2026-11-23.md)
- [2026-11-22](archive/2026-11-22.md)
- [2026-11-21](archive/2026-11-21.md)
- [2026-11-20](archive/2026-11-20.md)
- [2026-11-19](archive/2026-11-19.md)
- [2026-11-18](archive/2026-11-18.md)
- [2026-11-17](archive/2026-11-17.md)
- [2026-11-16](archive/2026-11-16.md)
- [2026-11-15](archive/2026-11-15.md)
- [2026-11-14](archive/2026-11-14.md)

Full list in [`archive/`](archive/).

---

## Scoring

Each item accumulates from 0:

1. **Source tier**: official primary source (AI company blog / announcement / paper) +40; major tech media (TechCrunch / The Verge / VentureBeat, etc.) +25; other (secondary reposts / forum threads) +10
2. **Category event weight**: a per-category cap, split into "major / normal" within a category (e.g. "model & product releases" major +45; "opinion & commentary" capped at +15)
3. **Keyword hits**: title or summary contains "released / open-source / funding / incident", etc. +15

Capped at 100 per item; **≥60 is flagged ⭐**. Full rationale (journalism's primary/secondary/tertiary source tiers + NewsGuard's 0–100/60 threshold + OpenSSF weighted-signal scoring) is below.

### Why it's designed this way

- **Source tiers** = journalism's primary / secondary / tertiary source model.
- **0–100 + a 60 threshold** mirrors [NewsGuard](https://www.newsguardtech.com/ratings/rating-process-criteria/)'s rating shape (≥60 = meets the basic bar).
- **Summing weighted signals** = the standard approach of [OpenSSF Criticality Score](https://github.com/ossf/criticality_score) for open-source projects.
- The specific numbers are custom-tuned for "AI news importance" and have no direct industry standard.

---

_Maintained automatically by PJ09_ai_news_search. Spot an error? Open an issue._
