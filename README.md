<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Fraud Operations Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Fraud-Operations/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Fraud-Operations?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Fraud-Operations/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Enterprise-Fraud-Operations?style=flat-square&color=blue" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Enterprise Fraud Operations

> **Curated Directory of Enterprise Fraud Prevention Platforms, Real-Time Risk Scoring Engines, AML/KYC Compliance Tools & Open-Source Fraud Ops Infrastructure**

**Last updated: December 2026**

This repository tracks the leading **commercial SaaS fraud platforms** and **open-source GitHub projects** powering modern **Enterprise Fraud Operations (Fraud Ops)**, **Payment Risk**, **Trust & Safety**, and **Anti-Money Laundering (AML)** teams. Whether you are building sub-50ms velocity feature stores, deterministic policy rules engines, browser/mobile device fingerprinting, graph-based fraud ring link analysis, or human-in-the-loop SAR/chargeback case management, this guide provides a structured benchmark of the ecosystem.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#-disclaimer)
- [⭐ Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The global **Fraud Detection and Prevention (FDP)** market is valued at approximately **$40.4B–$70.2B in 2026** (up from ~$34B–$56B in 2025) and is expanding at a **17%–19.6% CAGR**, fueled by real-time payments, generative-AI-driven scams, and stricter AML/KYC mandates. The sector exhibits **medium concentration**: core banking and enterprise payment suites are anchored by established giants (e.g., FICO, LexisNexis, NICE Actimize, Stripe), while the broader edge remains **heavily fragmented** with specialized cloud-native and AI-first vendors targeting behavioral biometrics, device intelligence, and synthetic identity defense.

---

## ☁️ SaaS / Hosted Platforms

*Sorted descending by company size (Valuation / Market Cap / Revenue).*

| Platform | Company Size (Valuation / Revenue) | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Radar for Fraud Teams](https://stripe.com)** | **$159B valuation** (~$6.8B annual revenue) | Machine-learning payment fraud prevention suite trained across billions of global Stripe transactions, offering custom rule builders, 3DS dynamic authentication, blocklists, and manual review queues. | **$10/month** (Radar Standard; Radar Plus from **$14/month**, Radar Pro from **$20/month**, or ~$0.05/screened transaction) | **Free forever (Radar Lite):** Included with standard Stripe processing; covers baseline ML fraud screening, card-testing prevention, and early fraud warnings (excludes custom rules, risk scores, and manual review queues). |
| **[LexisNexis ThreatMetrix](https://lexisnexis.com)** | **$71B–$76B market cap** (parent RELX PLC; LexisNexis ~$2.4B+ revenue) | Global digital identity intelligence and device-profiling network analyzing behavioral biometrics, device fingerprints, and cross-merchant threat signals in real time. | **From ~$500+/month** (fractional per-API-call pricing with annual minimum floors and implementation fees; quote-based) | **No self-serve free trial:** Evaluation requires a formal consultation, demo, or PoC through LexisNexis Risk Solutions. |
| **[FICO Falcon Fraud Manager](https://fico.com)** | **$13B market cap** ($2.535B FY26 revenue) | Industry-benchmark payment card and banking fraud detection engine powered by consortium neural networks, adaptive analytics, and real-time transaction scoring. | **From ~$250/month** (nominal directory base; enterprise contracts quote-based by FI size and transaction volume) | **No self-serve free trial:** Evaluation requires a formal product demo, consultation, or PoC with FICO. |
| **[NICE Actimize](https://niceactimize.com)** | **$5.2B market cap** (~$3.13B TTM revenue) | Enterprise financial crime, Anti-Money Laundering (AML), and autonomous fraud management suite trusted by tier-1 banks for transaction monitoring and regulatory reporting. | **~$50,000+/year** (estimated starting annual subscription for mid-sized institutions; quote-based) | **No self-serve free trial:** Evaluation requires a sales consultation and product demonstration. |
| **[Forter](https://forter.com)** | **$3B valuation** (~$100M–$200M est. ARR) | AI-driven identity and e-commerce fraud prevention platform delivering real-time automated approve/decline decisions across checkout, account login, and returns abuse. | **Quote-based** (priced by annual GMV, transaction volume, and selected modules) | **No self-serve free trial:** Evaluation is conducted via custom demos and parallel proof-of-concept (PoC) testing with sales. |
| **[Feedzai](https://feedzai.com)** | **$2B valuation** (~$50M+ est. ARR) | Enterprise AI-native RiskOps platform protecting global banks and payment processors against card fraud, authorized push payment (APP) scams, and money laundering. | **Quote-based** (enterprise annual licensing scaled by transaction volume and selected modules) | **No self-serve free trial:** Evaluation is offered via product demonstrations and scoped onboarding pilots/PoCs. |
| **[Sift](https://sift.com)** | **$1B+ valuation** (~$100M–$150M+ est. ARR) | Digital Trust & Safety platform uniting real-time payment fraud protection, account takeover (ATO) defense, content abuse detection, and automated dispute management. | **~$50,000+/year** (estimated enterprise contract minimum based on API/event volume; quote-based) | **No self-serve free trial:** Evaluation requires a custom product demo and sales consultation. |
| **[Riskified](https://riskified.com)** | **$650M–$850M market cap** ($300M–$400M+ annual revenue) | E-commerce fraud and chargeback protection platform offering guaranteed order approvals, policy abuse prevention, and automated dispute resolution. | **Performance-based % fee per transaction** (quote-based by annual e-commerce revenue; Shopify app free to install) | **No self-serve free trial:** Evaluation requires a sales consultation and custom demo. |
| **[Unit21](https://unit21.com)** | **$300M–$700M valuation** (~$10M–$20M+ est. ARR) | No-code Risk & Compliance infrastructure platform enabling fintech and fraud operations teams to configure real-time transaction monitoring rules, investigate alerts, and file SARs. | **~$33,000/year** (estimated starting annual contract based on transaction volume and modules; quote-based) | **No self-serve free trial:** Evaluation requires scheduling a custom demo and pilot program with sales. |
| **[Sardine](https://sardine.ai)** | **$250M–$660M valuation** (~$10M–$50M est. revenue) | Modern fraud, compliance, and behavior-biometrics platform combining device intelligence, instant ACH/card/crypto risk scoring, and unified KYC/AML case management. | **~$95,000/year** (estimated average annual contract with monthly platform fee + usage-based API/MAU charges; quote-based) | **No self-serve free trial:** Sandbox access and product demos are available only through sales. |
| **[secuveri](https://secuveri.com/)** | **Early stage** (Swiss GmbH, founded 2026) | Swiss identity and age verification API for KYC and fraud prevention: ID documents with NFC chip reading, selfie liveness and face match, morph and deepfake detection, sanctions/PEP screening and proof of address, with EU hosting (Vienna). | **CHF 0.89/verification** (ID check; KYC + AML CHF 1.19, age check CHF 0.29) | **Free tier:** 50 verifications free every month, free sandbox, CHF 50 live credit on approval. |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count.*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow automation engine connecting high-risk transaction webhooks to IP/email enrichment APIs, Slack escalation alerts, and account freeze actions.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise open-source BI platform layered over ClickHouse/PostgreSQL to monitor approval rates, false-positive ratios, chargeback rates by BIN/country, and rule hit metrics.

- **[NocoDB (`nocodb/nocodb`)](https://github.com/nocodb/nocodb)** [![Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source collaborative database platform widely used by Fraud Ops teams to build custom manual-review queues, chargeback evidence trackers, and analyst approval workflows.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source columnar OLAP database storing billions of payment, login, and device telemetry events for instant retrospective fraud rule backtesting and investigation.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and analytics tool for building real-time fraud KPI dashboards, chargeback cohort reports, and analyst queue metrics.

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com/juspay/hyperswitch)** [![Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  Modular open-source payment switch written in Rust featuring dynamic 3DS authentication routing, velocity-based processor failover, and webhook reconciliation.

- **[Directus (`directus/directus`)](https://github.com/directus/directus)** [![Stars](https://img.shields.io/github/stars/directus/directus?style=social&color=white)](https://github.com/directus/directus/stargazers)  
  Open-source data platform and headless CMS used by Fraud Ops teams to rapidly stand up internal case-review portals and dispute evidence workflows.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Distributed event streaming backbone powering real-time payment, login, and telemetry ingestion into fraud scoring and velocity-aggregation pipelines.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  Modern multi-threaded in-memory datastore serving as a high-throughput velocity counter and dynamic IP/BIN blocklist in real-time fraud pipelines.

- **[MLflow (`mlflow/mlflow`)](https://github.com/mlflow/mlflow)** [![Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Open-source MLOps lifecycle platform enabling risk data scientists to train, version, shadow-test, and deploy low-latency fraud scoring models.

- **[FingerprintJS (`fingerprintjs/fingerprintjs`)](https://github.com/fingerprintjs/fingerprintjs)** [![Stars](https://img.shields.io/github/stars/fingerprintjs/fingerprintjs?style=social&color=white)](https://github.com/fingerprintjs/fingerprintjs/stargazers)  
  Industry-standard open-source browser fingerprinting library generating persistent visitor identifiers from canvas, WebGL, audio, and browser attributes to detect multi-accounting and emulator spoofing.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  Sub-millisecond open-source in-memory datastore serving as real-time velocity counters, HyperLogLog unique-device trackers, and dynamic IP/BIN blocklists.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Premier open-source stateful stream processing engine used by fintechs and banks to compute real-time sliding-window velocity features (e.g., card attempts per IP/device in 5 minutes).

- **[Anubis (`TecharoHQ/anubis`)](https://github.com/TecharoHQ/anubis)** [![Stars](https://img.shields.io/github/stars/TecharoHQ/anubis?style=social&color=white)](https://github.com/TecharoHQ/anubis/stargazers)  
  Privacy-first open-source Proof-of-Work challenge proxy stopping automated card-testing bots and account-takeover scripts at checkout and login.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com/tigerbeetle/tigerbeetle)** [![Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers)  
  Strictly serializable open-source financial accounting database supporting two-phase pending holds/voids for quarantining suspicious payouts pending manual fraud review.

- **[Neo4j Community Edition (`neo4j/neo4j`)](https://github.com/neo4j/neo4j)** [![Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  Open-source native graph database empowering fraud investigators to uncover synthetic identity rings, shared devices, and mule account networks.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com/crowdsecurity/crowdsec)** [![Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative open-source Intrusion Prevention System (IPS) and threat-intelligence engine detecting credential stuffing, carding attacks, and malicious IPs across edge proxies.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated declarative policy-as-code engine (`Rego`) widely deployed as a real-time authorization and transaction risk-gating microservice.

- **[Feast (`feast-dev/feast`)](https://github.com/feast-dev/feast)** [![Stars](https://img.shields.io/github/stars/feast-dev/feast?style=social&color=white)](https://github.com/feast-dev/feast/stargazers)  
  Leading open-source Feature Store for machine learning serving consistent historical training features and low-latency online fraud model features without training-serving skew.

- **[Apache Drools (`apache/incubator-kie-drools`)](https://github.com/apache/incubator-kie-drools)** [![Stars](https://img.shields.io/github/stars/apache/incubator-kie-drools?style=social&color=white)](https://github.com/apache/incubator-kie-drools/stargazers)  
  Enterprise-grade open-source Business Rules Management System (BRMS) and Complex Event Processing (CEP) engine built on the Rete/Phreak algorithm for stateful fraud pattern matching.

- **[KServe (`kserve/kserve`)](https://github.com/kserve/kserve)** [![Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  Kubernetes-native model-serving platform enabling risk data scientists to deploy, autoscale, and canary-test low-latency fraud scoring models.

- **[Apache AGE (`apache/age`)](https://github.com/apache/age)** [![Stars](https://img.shields.io/github/stars/apache/age?style=social&color=white)](https://github.com/apache/age/stargazers)  
  PostgreSQL graph extension enabling SQL + Cypher queries to uncover linked fraud rings, shared payment instruments, and mule networks.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com/TheHive-Project/TheHive)** [![Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable open-source incident and investigation case management platform easily adapted by Trust & Safety teams for alert triage, observable enrichment, and analyst SLA tracking.

- **[ALTCHA (`altcha-org/altcha`)](https://github.com/altcha-org/altcha)** [![Stars](https://img.shields.io/github/stars/altcha-org/altcha?style=social&color=white)](https://github.com/altcha-org/altcha/stargazers)  
  Privacy-first open-source Proof-of-Work CAPTCHA widget stopping automated card-testing bots and account-takeover scripts without tracking cookies.

- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com/gorules/zen)** [![Stars](https://img.shields.io/github/stars/gorules/zen?style=social&color=white)](https://github.com/gorules/zen/stargazers)  
  Flagship, ultra-fast open-source business rules engine written in Rust (with Node.js, Python, and Go bindings) enabling fraud ops teams to author and execute JSON Decision Tables and risk rules in microseconds.

- **[Formance Ledger (`formancehq/ledger`)](https://github.com/formancehq/ledger)** [![Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)  
  Open-source programmable double-entry financial ledger supporting holds, reversals, and audit trails for suspicious transaction quarantine.

- **[OpenSanctions (`opensanctions/opensanctions`)](https://github.com/opensanctions/opensanctions)** [![Stars](https://img.shields.io/github/stars/opensanctions/opensanctions?style=social&color=white)](https://github.com/opensanctions/opensanctions/stargazers)  
  Comprehensive open-source entity-matching and sanctions/PEP intelligence database aggregating global watchlists, criminal records, and Politically Exposed Persons for KYC/AML screening.

- **[Moov Watchman (`moov-io/watchman`)](https://github.com/moov-io/watchman)** [![Stars](https://img.shields.io/github/stars/moov-io/watchman?style=social&color=white)](https://github.com/moov-io/watchman/stargazers)  
  High-speed open-source HTTP service and Go library for real-time OFAC sanctions screening, fuzzy name matching, and AML compliance checks on payments and customers.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⚠️ Disclaimer

This list is provided for informational and educational purposes only. Pricing, valuations, and Stars_Counts reflect publicly available data at the time of update and may change.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Fraud-Operations&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Fraud-Operations&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Fraud Operations**! If you found this directory helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your Fraud Ops, Risk, and FinTech network
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
