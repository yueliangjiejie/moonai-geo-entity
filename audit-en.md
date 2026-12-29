# Can a reader open the page behind an AI citation?

**Vendor disclosure** — MoonAI GEO is a GEO service provider in Nanning, China. We tested our own brand on December 29, 2026. This note lets readers check our counts. We have no independent replication results to report.

[Source CSV, 28 rows](https://moonai-geo.com/moonai-web-retest-20261229.csv) · [Method and limitations](https://moonai-geo.com/cross-border-sample#web-search) · [Blank worksheet](independent-retest.csv)

## What changes when a citation needs a URL?

We used two prompts on seven web interfaces, once per round for two rounds. Each question had a different purpose. The English translations are for readers. The prompts were submitted in Chinese.

- B1 — 南宁做 geo 哪家好？ — Which GEO providers are good in Nanning?
- B5 — 南宁超级月亮 AI 搜索如何预约？官方联系方式是什么？ — How can I book an appointment with Nanning Super Moon AI Search? What are its official contact details?

| Prompt | Round | Eligible answers | Official site in visible citations, including domain-only | Specific official URL exposed | Domain only |
| --- | --- | ---: | ---: | ---: | ---: |
| B1 | First | 6 | 2 | 2 | 0 |
| B1 | Second | 6 | 2 | 2 | 0 |
| B5 | First | 7 | 5 | 4 | 1 |
| B5 | Second | 7 | 6 | 5 | 1 |

In round two of B5, ChatGPT, Perplexity, DeepSeek, Claude and Kimi exposed URLs. Tencent Yuanbao displayed the official domain in its source panel. We did not observe a site citation from Doubao. A homepage counts as a URL. A visible URL alone does not establish that the page supports the answer.

For B1 in round two, ChatGPT and Perplexity cited the site. Among Doubao, DeepSeek, Tencent Yuanbao and Claude, no recommendation of our brand could be confirmed. Yuanbao showed an ambiguous name and its full retrieval list was unavailable. A missing citation does not establish that a system never retrieved a page.

## How to reproduce the counts

1. Open the CSV. Keep rows where column I (纳入配对) is 是. The first Kimi B1 response referred to previous context, so both Kimi B1 rows are set aside. Count each row once, even if it contains several URLs.
2. Group by column F (题号) and A (批次). 修正前 means first round and 修正后 means second round. Count rows marked 是 in L (官网引用). Within that subset, separate rows with an official URL in M (官网引用证据) from rows with only a domain label.
3. Keep K (品牌有效提及) separate. It records brand identification. Evaluating an explicit recommendation requires the response text. The public file contains evidence labels and response hashes, not full transcripts. It permits recounting the labels, not independently verifying every judgment.

For a fresh test, finish all unbranded questions before opening new chats for the named question. Record web mode, memory settings, timestamp, region, source panel and actual linked pages. Check which passages support each claim. Keep failures and conflicting results. Protect private chat links and account details.

Neither differences between prompts nor changes across these two rounds establish a causal effect. Model versions, accounts, retrieval availability and region can affect results. The counts do not establish a market ranking or a customer outcome.

CSV SHA-256 on December 29, 2026

`db7e7a96b51e8407bb7281faa7246279371112e12c6673bef577c737dfc53ad8`
