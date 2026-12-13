<p align="center">
  <img src="assets/banner.svg" alt="Awesome Conversational BI & Natural Language Analytics Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Conversational-BI-Natural-Language-Analytics/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Conversational BI & Natural Language Analytics

> **A curated, SEO-indexed directory of the top Conversational Business Intelligence (GenBI), Natural Language Analytics, Text-to-SQL, and Semantic Layer platforms—comparing enterprise SaaS tools and self-hosted open-source GitHub projects.**  
> *Last updated: December 2026*

This repository tracks notable **SaaS platforms** and **open-source projects** for **Conversational BI & Natural Language Analytics**. These tools let business users ask questions in plain English and get back governed SQL, charts, tables, and narrative insights—covering everything from enterprise GenBI platforms with managed semantic layers to self-hosted open-source engines.

**Key Topics:** `Conversational BI` · `Natural Language Analytics` · `Text-to-SQL` · `GenBI` · `Semantic Layer` · `Self-Hosted AI Analytics` · `Chat BI`

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The specialized **Conversational BI and AI-powered analytics** market is scaling rapidly toward a **$28+ billion valuation by the late 2020s** (with >30% CAGR in enterprise AI data analytics software), built atop a broader global NLP/text analytics market valued at **$36.8B–$45.7B** in 2025–2026.
- **Market Structure (Moderately Fragmented, Top-Heavy):** The sector is **moderately fragmented** overall—driven by low barriers to entry for specialized Text-to-SQL agents, semantic layers, and agentic BI startups—while remaining **concentrated at the top**, where cloud and BI incumbents (Microsoft, Salesforce/Tableau, Databricks) leverage existing enterprise data stacks to bundle native natural-language assistants.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Power BI Copilot](https://powerbi.microsoft.com/)** *(Microsoft)* | Natural-language report generation and Q&A grounded in semantic models. Best for Microsoft-heavy organizations already paying for Fabric or Premium capacity. | Starts at **~$262.80/month** (Azure Pay-As-You-Go for Fabric **F2** capacity) + **$14/user/month** (Power BI Pro) or **$24/user/month** (PPU) for users below F64. | **60-day free Fabric trial** (provisions 64-unit trial capacity), **but Copilot & AI experiences are excluded** from the free trial and require a paid F2+ capacity. | **~$346.4B** TTM revenue / **~$3.27T** market cap (Microsoft) |
| **[Tableau Pulse](https://www.tableau.com/)** *(Salesforce)* | Proactive AI-driven insights delivered into Slack, Teams, and email. Best for teams wanting automated metric digests without a separate conversational tool. | Starts at **$15/user/month** (Viewer, Standard annual) for basic Pulse; **$42/user/month** (Explorer) and **$75/user/month** (Creator). Enhanced Pulse AI requires **Enterprise** (**$35/user/month** Viewer, **$115/user/month** Creator). | **14-day free trial** (no credit card required), mirroring full **Creator** tier capabilities (100+ connectors, Desktop + Cloud); account becomes inactive after 14 days unless upgraded. | **~$41–$45B** annual revenue (Salesforce; Tableau acquired for **$15.7B**) |
| **[Databricks Genie](https://www.databricks.com/)** *(Databricks)* | Conversational analytics natively embedded in the Databricks lakehouse. Best for organizations standardized on Databricks who want GenBI without a separate vendor. | **Pay-as-you-go** starting at **~$0.07/DBU** for LLM usage after free allowance (plus underlying SQL warehouse compute). Genie One & Genie Agents are **free through Jan 31, 2027**. | **150 DBUs/month free** per named user (≈$10.50/mo value). Free Edition / trial workspaces cap serverless SQL warehouse sizing, active pipelines/apps, and Agent Mode rate limits. | **$7B+** annual revenue run-rate / **$190B** valuation |
| **[ThoughtSpot Sage (Spotter)](https://www.thoughtspot.com/)** *(ThoughtSpot)* | Search-first analytics with a natural-language bar (Sage renamed Spotter). Best for teams wanting a search bar instead of fixed dashboards. | **Essentials** starts at **$25/user/month** (billed annually, 5–50 users, up to 25M rows); **Pro** starts at **$50/user/month** (or $0.10/credit) for full Spotter AI features. | **14-day free trial** for cloud & embedded environments (restricted user seats, query credits, and warehouse connections) + free developer sandbox (25M row cap). | **$150M+** ARR / **$4.2B** valuation |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending) for teams seeking **data sovereignty**, **self-hosted Text-to-SQL**, and **governed semantic layers**:

1. **[Metabase (Metabot)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
   **Mature open-source BI with natural-language Q&A.** AGPL licensed. Includes a semantic layer (metrics, measures, glossary), inherits existing permissions, and is model-agnostic (Anthropic, OpenAI, Bedrock, Gemini). Best for teams already on Metabase.

2. **[MindsDB](https://github.com/mindsdb/mindsdb)** [![GitHub_Stars](https://img.shields.io/github/stars/mindsdb/mindsdb?style=social&color=white)](https://github.com/mindsdb/mindsdb/stargazers)  
   **AI-native federated query & conversational analytics engine.** Connects hundreds of data sources and allows querying structured and unstructured data using natural language and AI-augmented SQL.

3. **[PandasAI](https://github.com/sinaptik-ai/pandas-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/sinaptik-ai/pandas-ai?style=social&color=white)](https://github.com/sinaptik-ai/pandas-ai/stargazers)  
   **Conversational interface over Pandas DataFrames and SQL databases.** Enables natural-language data analysis, LLM-generated Python/SQL, and automated chart generation.

4. **[Vanna (`asksql` fork)](https://github.com/vanna-ai/vanna)** [![GitHub_Stars](https://img.shields.io/github/stars/vanna-ai/vanna?style=social&color=white)](https://github.com/vanna-ai/vanna/stargazers)  
   **Popular MIT-licensed RAG-based Text-to-SQL framework** (with the security-focused **[asksql](https://pypi.org/project/asksql/)** community fork adding read-only SQL by default, row-level security, per-user audit logs, and `<vanna-chat>` streaming web components).

5. **[Cube](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
   **Universal semantic layer for AI & BI.** Provides governed metric definitions, caching, and access control so LLMs and conversational BI agents query consistent business logic.

6. **[DB-GPT](https://github.com/eosphoros-ai/DB-GPT)** [![GitHub_Stars](https://img.shields.io/github/stars/eosphoros-ai/DB-GPT?style=social&color=white)](https://github.com/eosphoros-ai/DB-GPT/stargazers)  
   **AI-native data app framework with Text-to-SQL & multi-agent workflows.** Supports private/local LLMs, RAG over database schemas, and automated chart/report generation.

7. **[WrenAI](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
   **Governance-focused open-source GenBI engine.** Apache-2.0 core built on Rust & Apache DataFusion. Uses **MDL (Modeling Definition Language)** in version-controlled YAML/Markdown for governed Text-to-SQL across 22+ data sources (BigQuery, Snowflake, Databricks, ClickHouse, Postgres).

8. **[Lightdash](https://github.com/lightdash/lightdash)** [![GitHub_Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
   **Open-source BI & AI analytics platform built on dbt.** Turns dbt models into a governed semantic layer with self-serve exploration and natural-language AI querying.

9. **[SQLChat](https://github.com/sqlchat/sqlchat)** [![GitHub_Stars](https://img.shields.io/github/stars/sqlchat/sqlchat?style=social&color=white)](https://github.com/sqlchat/sqlchat/stargazers)  
   **Chat-based SQL client using natural language.** Lightweight web interface for querying PostgreSQL, MySQL, MSSQL, and TiDB via conversational prompts.

10. **[SuperSonic](https://github.com/tencentmusic/supersonic)** [![GitHub_Stars](https://img.shields.io/github/stars/tencentmusic/supersonic?style=social&color=white)](https://github.com/tencentmusic/supersonic/stargazers)  
    **Chat BI & Headless BI platform with logical semantic modeling.** MIT licensed, Java services with Docker Compose deployment. Separates physical data sources from logical metrics, dimensions, and terms.

11. **[DataLine](https://github.com/RamiAwar/dataline)** [![GitHub_Stars](https://img.shields.io/github/stars/RamiAwar/dataline?style=social&color=white)](https://github.com/RamiAwar/dataline/stargazers)  
    **Self-hosted, privacy-first chat-with-your-database tool.** Local-first desktop/web app for natural-language SQL, charts, and data exploration.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source (with GitHub stargazers badge for open-source).
4. Submit a PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Conversational-BI-Natural-Language-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Conversational-BI-Natural-Language-Analytics&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring and supporting this repository! 🙏

If you found this list helpful, please consider:
- ⭐ **Starring** the repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and maintenance!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Conversational BI platforms execute generated SQL against production databases; enforce **read-only database roles** for LLM-generated queries where possible, validate generated SQL before execution, and audit query logs for anomalies.
- **The semantic layer is the difference between a demo and a production tool.** Validate whether you need a governed semantic layer (WrenAI, Cube, SuperSonic, Lightdash), a secure agent (Vanna/asksql), or a managed platform (Databricks Genie, Power BI Copilot, Tableau Pulse) before committing.

---

**Made for data analysts, BI developers, and organizations building natural-language analytics infrastructure.**  
Let's make conversational BI more open, governed, and accurate.
