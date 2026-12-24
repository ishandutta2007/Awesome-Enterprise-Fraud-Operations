# Awesome-Enterprise-Fraud-Operations

## Top Enterprise Fraud Operations Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Real-Time Transaction Risk Scoring, Fraud Rules Engines, Device Fingerprinting & Bot Defense, Graph Fraud Ring Detection, AML/KYC Case Management & Velocity Feature Stores*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Fraud Operations**. These platforms, real-time decisioning engines, and investigation workbenches protect payments, banking, and e-commerce operations—combining sub-50ms velocity feature aggregation, deterministic policy rules, machine learning risk scoring, browser/mobile device fingerprinting, graph-based fraud ring link analysis, and human-in-the-loop SAR/chargeback case management.



**Examples** include Stripe Radar for Fraud Teams, Sift, Forter, Riskified, LexisNexis ThreatMetrix, Feedzai, NICE Actimize, FICO Falcon Fraud Manager, Sardine, and Unit21 (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, real-time fraud decisioning & rules engines (Open Policy Agent, Drools, Bullhorn/Radar-style rule engines, GoRules), device fingerprinting & bot detection (FingerprintJS, Anubis, CrowdSec), graph link analysis & AML/KYC case management (Neo4j, Apache Age, OpenSanctions, Moov Watchman), and real-time velocity counters (Valkey/Redis, Apache Flink, Feast) — ideal for fraud ops leaders, risk engineers, fintech architects, and trust & safety teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Stripe Radar for Fraud Teams](https://stripe.com)** | Machine-learning payment fraud prevention suite trained across billions of global Stripe transactions, offering custom rule builders, 3DS dynamic authentication, blocklists, and manual review queues. | **$10/month** (Radar Standard; Radar Plus from **$14/month**, Radar Pro from **$20/month**, or ~$0.05/screened transaction) | **Free forever (Radar Lite):** Included with standard Stripe processing; covers baseline ML fraud screening, card-testing prevention, and early fraud warnings (excludes custom rules, risk scores, and manual review queues). |
| **[Sift](https://sift.com)** | Digital Trust & Safety platform uniting real-time payment fraud protection, account takeover (ATO) defense, content abuse detection, and automated dispute management. | **~$50,000+/year** (estimated enterprise contract minimum based on API/event volume; quote-based) | **No self-serve free trial:** Evaluation requires a custom product demo and sales consultation. |
| **[Forter](https://forter.com)** | AI-driven identity and e-commerce fraud prevention platform delivering real-time automated approve/decline decisions across checkout, account login, and returns abuse. | **Quote-based** (priced by annual GMV, transaction volume, and selected modules) | **No self-serve free trial:** Evaluation is conducted via custom demos and parallel proof-of-concept (PoC) testing with sales. |
| **[Riskified](https://riskified.com)** | E-commerce fraud and chargeback protection platform offering guaranteed order approvals, policy abuse prevention, and automated dispute resolution. | **Performance-based % fee per transaction** (quote-based by annual e-commerce revenue; Shopify app free to install) | **No self-serve free trial:** Evaluation requires a sales consultation and custom demo. |
| **[LexisNexis ThreatMetrix](https://lexisnexis.com)** | Global digital identity intelligence and device-profiling network analyzing behavioral biometrics, device fingerprints, and cross-merchant threat signals in real time. | **From ~$500+/month** (fractional per-API-call pricing with annual minimum floors and implementation fees; quote-based) | **No self-serve free trial:** Evaluation requires a formal consultation, demo, or PoC through LexisNexis Risk Solutions. |
| **[Feedzai](https://feedzai.com)** | Enterprise AI-native RiskOps platform protecting global banks and payment processors against card fraud, authorized push payment (APP) scams, and money laundering. | **Quote-based** (enterprise annual licensing scaled by transaction volume and selected modules) | **No self-serve free trial:** Evaluation is offered via product demonstrations and scoped onboarding pilots/PoCs. |
| **[NICE Actimize](https://niceactimize.com)** | Enterprise financial crime, Anti-Money Laundering (AML), and autonomous fraud management suite trusted by tier-1 banks for transaction monitoring and regulatory reporting. | **~$50,000+/year** (estimated starting annual subscription for mid-sized institutions; quote-based) | **No self-serve free trial:** Evaluation requires a sales consultation and product demonstration. |
| **[FICO Falcon Fraud Manager](https://fico.com)** | Industry-benchmark payment card and banking fraud detection engine powered by consortium neural networks, adaptive analytics, and real-time transaction scoring. | **From ~$250/month** (nominal directory base; enterprise contracts quote-based by FI size and transaction volume) | **No self-serve free trial:** Evaluation requires a formal product demo, consultation, or PoC with FICO. |
| **[Sardine](https://sardine.ai)** | Modern fraud, compliance, and behavior-biometrics platform combining device intelligence, instant ACH/card/crypto risk scoring, and unified KYC/AML case management. | **~$95,000/year** (estimated average annual contract with monthly platform fee + usage-based API/MAU charges; quote-based) | **No self-serve free trial:** Sandbox access and product demos are available only through sales. |
| **[Unit21](https://unit21.com)** | No-code Risk & Compliance infrastructure platform enabling fintech and fraud operations teams to configure real-time transaction monitoring rules, investigate alerts, and file SARs. | **~$33,000/year** (estimated starting annual contract based on transaction volume and modules; quote-based) | **No self-serve free trial:** Evaluation requires scheduling a custom demo and pilot program with sales. |



## Open-Source GitHub Projects



- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  

  Flagship, ultra-fast open-source business rules engine written in Rust (with Node.js, Python, and Go bindings) enabling fraud ops teams to author and execute JSON Decision Tables and risk rules in microseconds.



- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com)**  

  CNCF graduated declarative policy-as-code engine (`Rego`) widely deployed as a real-time authorization and transaction risk-gating microservice.



- **[Apache Drools (`apache/incubator-kie-drools`)](https://github.com)**  

  Enterprise-grade open-source Business Rules Management System (BRMS) and Complex Event Processing (CEP) engine built on the Rete/Phreak algorithm for stateful fraud pattern matching.



- **[FingerprintJS (`fingerprintjs/fingerprintjs`)](https://github.com)**  

  Industry-standard open-source browser fingerprinting library generating persistent visitor identifiers from canvas, WebGL, audio, and browser attributes to detect multi-accounting and emulator spoofing.



- **[OpenSanctions (`opensanctions/opensanctions`)](https://github.com)**  

  Comprehensive open-source entity-matching and sanctions/PEP intelligence database aggregating global watchlists, criminal records, and Politically Exposed Persons for KYC/AML screening.



- **[Moov Watchman (`moov-io/watchman`)](https://github.com)**  

  High-speed open-source HTTP service and Go library for real-time OFAC sanctions screening, fuzzy name matching, and AML compliance checks on payments and customers.



- **[Apache Flink (`apache/flink`)](https://github.com)**  

  Premier open-source stateful stream processing engine used by fintechs and banks to compute real-time sliding-window velocity features (e.g., card attempts per IP/device in 5 minutes).



- **[Valkey (`valkey-io/valkey`) & Dragonfly (`dragonflydb/dragonfly`)](https://github.com)**  

  Sub-millisecond open-source in-memory datastores serving as real-time velocity counters, HyperLogLog unique-device trackers, and dynamic IP/BIN blocklists in fraud pipelines.



- **[Feast (`feast-dev/feast`)](https://github.com)**  

  Leading open-source Feature Store for machine learning serving consistent historical training features and low-latency online fraud model features without training-serving skew.



- **[Neo4j Community Edition (`neo4j/neo4j`) & Apache AGE (`apache/age`)](https://github.com)**  

  Open-source native graph database and PostgreSQL graph extension empowering fraud investigators to uncover synthetic identity rings, shared devices, and mule account networks.



- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)**  

  Collaborative open-source Intrusion Prevention System (IPS) and threat-intelligence engine detecting credential stuffing, carding attacks, and malicious IPs across edge proxies.



- **[Anubis (`TecharoHQ/anubis`) & ALTCHA (`altcha-org/altcha`)](https://github.com)**  

  Privacy-first open-source Proof-of-Work challenge proxies and CAPTCHA widgets stopping automated card-testing bots and account-takeover scripts at checkout and login.



- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com)**  

  Modular open-source payment switch written in Rust featuring dynamic 3DS authentication routing, velocity-based processor failover, and webhook reconciliation.



- **[TigerBeetle (`tigerbeetle/tigerbeetle`) & Formance Ledger (`formancehq/ledger`)](https://github.com)**  

  Strictly serializable open-source double-entry financial ledgers supporting two-phase pending holds/voids for quarantining suspicious payouts pending manual fraud review.



- **[TheHive (`TheHive-Project/TheHive`)](https://github.com)**  

  Scalable open-source incident and investigation case management platform easily adapted by Trust & Safety teams for alert triage, observable enrichment, and analyst SLA tracking.



- **[NocoDB (`nocodb/nocodb`) & Directus (`directus/directus`)](https://github.com)**  

  Open-source collaborative database platforms widely used by Fraud Ops teams to build custom manual-review queues, chargeback evidence trackers, and analyst approval workflows.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation engine connecting high-risk transaction webhooks to IP/email enrichment APIs, Slack escalation alerts, and account freeze actions.



- **[MLflow (`mlflow/mlflow`) & KServe (`kserve/kserve`)](https://github.com)**  

  Open-source MLOps lifecycle and Kubernetes model-serving platforms enabling risk data scientists to train, version, shadow-test, and deploy low-latency fraud scoring models.



- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  

  Blazing-fast open-source columnar OLAP database storing billions of payment, login, and device telemetry events for instant retrospective fraud rule backtesting and investigation.



- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  

  Enterprise open-source BI platforms layered over ClickHouse/PostgreSQL to monitor approval rates, false-positive ratios, chargeback rates by BIN/country, and rule hit metrics.



### Additional Strong Open-Source Options
