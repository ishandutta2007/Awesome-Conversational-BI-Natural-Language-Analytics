# Awesome-Conversational-BI-Natural-Language-Analytics

## Top Conversational BI & Natural Language Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Text-to-SQL, Semantic Layers & Self-Hosted GenBI Agents*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Conversational BI & Natural Language Analytics**. These tools let business users ask questions in plain English and get back charts, tables, and narratives—covering everything from enterprise GenBI platforms with managed semantic layers to open-source engines that translate natural language into governed SQL against your own databases.

**Examples** include Databricks Genie, ThoughtSpot Sage/Spotter, Power BI Copilot, WrenAI, Vanna (asksql), and SuperSonic (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted conversational analytics, open-source text-to-SQL, and community-driven semantic layers—ideal for teams seeking data sovereignty, avoiding per-query AI fees that compound with usage, and maintaining full control over how metrics are defined and queried. The open-source landscape is genuinely functional: **WrenAI** provides an Apache-2.0 semantic engine with 16k+ stars and MDL-based governance [citation:1][citation:13], **asksql (Vanna fork)** offers a security-focused MIT-licensed text-to-SQL agent with row-level security [citation:7], and **SuperSonic** delivers a MIT-licensed Chat BI platform with logical semantic modeling [citation:1].

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Genie](https://www.databricks.com/)**  
  **Conversational analytics natively embedded in the Databricks lakehouse.** **Genie One and Genie Agents are free through January 31, 2027**—a promotional window that removes cost barriers for evaluation [citation:2][citation:9]. **Pay-as-you-go pricing after the promo**: **150 DBUs of free LLM usage per user monthly** (≈$10.50 in US East), with overages billed in DBUs [citation:2][citation:9]. Best for organizations already standardized on Databricks who want GenBI without a separate vendor.

- **[ThoughtSpot Sage (Spotter)](https://www.thoughtspot.com/)**  
  **Search-first analytics with a natural-language bar.** **Sage has been renamed Spotter**—buyers should confirm which name applies to their contract [citation:3]. **Pricing from ~$25/user/month** (Essentials, 5–50 users); enterprise deployments reach **$95+/user/month** [citation:3][citation:10]. **Real-world TCO**: first-year estimates of **$77.6K–$190.4K** for one production workspace, including implementation, integration, and staff time [citation:3]. Best for companies whose staff repeatedly ask the same sales or operations questions and want a search bar instead of fixed dashboards.

- **[Power BI Copilot](https://powerbi.microsoft.com/)**  
  **Natural-language report generation and Q&A grounded in semantic models.** **Requires a paid Fabric capacity (F2+, ~$263/month) or Power BI Premium (P1+)**—Pro ($14/user) and PPU ($24/user) licenses alone are **not sufficient** [citation:4][citation:11]. **Copilot usage is metered against capacity units**; token consumption drives billing [citation:11]. Best for Microsoft-heavy organizations already paying for Fabric or Premium capacity.

- **[Tableau Pulse](https://www.tableau.com/)**  
  **Proactive insights delivered into Slack, Teams, and email.** **Basic Pulse is included free with all Tableau Cloud editions**; **enhanced Q&A and agentic features require Tableau+** (enterprise quote) [citation:5][citation:12]. **Tableau Cloud pricing**: Viewer from **$15/user/month**, Explorer from **$42**, Creator from **$75** (Standard, annual) [citation:5][citation:12]. Best for teams wanting AI-driven metric summaries without a separate conversational tool.

## Open-Source GitHub Projects

- **[WrenAI](https://github.com/Canner/WrenAI)**  
  **The most governance-focused open-source GenBI engine.** **Apache-2.0 core**, **16k+ GitHub stars**, Rust core built on Apache DataFusion [citation:1][citation:13]. **MDL (Modeling Definition Language) semantic layer**: models, relationships, calculated fields, and metric definitions live in **version-controlled YAML/Markdown** you review in a pull request—business logic becomes an asset you own and diff, not tribal knowledge locked in a vendor UI [citation:1][citation:13]. **Governed text-to-SQL** across **22+ data sources** (BigQuery, Snowflake, Databricks, ClickHouse, Postgres, and more) [citation:1][citation:6]. **Agent-ready**: Claude Code, Cursor, Cline, LangChain, and Pydantic AI call Wren as a context layer rather than a separate tool [citation:13]. **Trade-off**: the open-source core focuses on query accuracy—full GenBI dashboards, embedding APIs, and row/column-level security are **commercial edition** features [citation:1]. **Best for teams wanting a governed semantic layer** they can audit and version-control, with an upgrade path to commercial governance.

- **[asksql (Vanna fork)](https://pypi.org/project/asksql/)**  
  **The security-focused community continuation of Vanna.** **MIT licensed**—keeps the `vanna` import name for compatibility [citation:7]. **Critical security fix**: **SQL generated by the LLM is now read-only by default**; write operations require explicit opt-in (`allow_write_sql: True`) [citation:7]. **Enterprise features**: user-aware permissions that flow through prompts, tool execution, and SQL filtering; **row-level security**; **audit logs** per user; per-user rate limiting via lifecycle hooks [citation:7]. **Streaming responses** with tables, charts, SQL blocks, and narrative summaries via a pre-built `<vanna-chat>` web component [citation:7]. **Works with PostgreSQL, MySQL, Snowflake, BigQuery, Redshift, SQLite, Oracle, SQL Server, DuckDB, ClickHouse**, and more [citation:7]. **Best for teams wanting a secure, self-hosted text-to-SQL agent** with enterprise controls—particularly those who evaluated Vanna but need the read-only fix and audit trails.

- **[SuperSonic](https://github.com/tencentmusic/supersonic)**  
  **A Chat BI and Headless BI platform with logical semantic modeling.** **MIT licensed**, Java services with Docker Compose deployment [citation:1]. **Semantic model**: separates physical data sources from logical metrics, dimensions, and terms—the foundation for accurate natural-language queries [citation:1]. **Permissions**: login and JWT support; fine-grained permissions require version-specific verification [citation:1]. **Best for Java-centric teams** wanting a complete Chat BI platform with semantic modeling rather than a library to embed.

### Additional Strong Open-Source Options

- **Metabase (Metabot)** — **Mature open-source BI with natural-language Q&A.** **AGPL licensed**; the **AGPL network clause** may require source disclosure if you offer modified Metabase as a service [citation:1]. **Semantic layer** includes metrics, measures, and a glossary; permissions carry over from Metabase's existing model [citation:1]. **Model-agnostic**: connect Anthropic, OpenAI, Bedrock, or Gemini yourself [citation:1]. **Best for teams already on Metabase** wanting conversational queries without a new platform.
- **DataLine** — **Self-hosted chat-with-your-database tool** focused on privacy and local-first use, with natural-language SQL, charts, and data exploration [citation:8][citation:15].
- **PandasAI** — **Conversational interface over Pandas dataframes and SQL databases** with LLM-generated analysis and charts [citation:8][citation:15].
- **DB-GPT** — **AI-native data app framework with text-to-SQL** capabilities [citation:15].
- **SQLChat** — **Chat-based SQL client using natural language** [citation:15].

**Frameworks for building custom systems**: Choose **WrenAI** for a governed, version-controlled semantic layer that feeds AI agents, **asksql** for a secure read-only text-to-SQL agent with audit trails, and **SuperSonic** for a complete Chat BI platform with logical modeling. For teams already on Metabase, **Metabot** adds conversational Q&A without leaving the ecosystem.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Conversational BI platforms execute generated SQL against production databases; enforce **read-only database roles** for LLM-generated queries where possible (asksql defaults to read-only [citation:7]), validate generated SQL before execution, and audit query logs for anomalies.
- **The semantic layer is the difference between a demo and a production tool.** **WrenAI's MDL** makes metric definitions reviewable in pull requests—accuracy depends on the model, not the LLM [citation:1][citation:13]. **Metabase's Metabot** inherits existing permissions but carries AGPL obligations if you offer it as a service [citation:1]. **Power BI Copilot requires Fabric capacity**—Pro licenses alone are insufficient, and capacity costs start at ~$263/month [citation:4][citation:11]. **Databricks Genie is free through January 2027**, making it a low-risk evaluation window [citation:2]. **ThoughtSpot's Sage was renamed Spotter**—confirm naming during procurement [citation:3]. **Validate whether you need a governed semantic layer (WrenAI, SuperSonic), a secure agent (asksql), or a managed platform (Genie, Copilot)** before committing.

---

**Made for data analysts, BI developers, and organizations building natural-language analytics infrastructure.**  
Let's make conversational BI more open, governed, and accurate.
