**1. Overview**
BankingSLM is a domain‑specific Small Language Model designed for banking, built as part of the Infosys Topaz COE in collaboration with NVIDIA and Sarvam AI.
 It enables secure, compliant, and context‑aware AI capabilities across lending, payments, risk, compliance, and operations.
This page documents the architecture, innovation, and enterprise adoption strategy.

**2. Architecture**
BankingSLM is built on a three‑layer architecture:

A. Foundation Layer
Base model optimized using NVIDIA NeMo + Sarvam AI stack
Tokenizer enriched with banking‑specific vocabulary
Domain‑aligned embeddings for payments, lending, AML, KYC, risk, and compliance

B. Domain Adaptation Layer
Fine‑tuning using curated banking corpora
Reinforcement Learning from Domain Experts (RLDE)
Retrieval‑Augmented Generation (RAG) with secure enterprise connectors
Guardrails for regulatory compliance (OCC, CFPB, Basel)

C. Enterprise Integration Layer
API‑based access for internal applications
Prompt Flow pipelines for evaluation and governance
Audit logging, traceability, and model explainability
Integration with State Street modernization roadmap

**3. Role**
Served as:
Co‑developer and SME for BankingSLM
Architect for domain adaptation strategy
Designer of prompt evaluation and governance flows
Contributor to enterprise adoption at State Street
Author of reusable prompt templates and banking‑specific RAG patterns
Work shaped the model’s architecture, evaluation, and enterprise readiness.

**4. Innovation**
BankingSLM introduced several industry‑first innovations:
Banking‑specific tokenizer with 4,000+ domain tokens
Risk‑aware prompting for regulated workflows
Explainable AI layer for audit and compliance
Modular RAG architecture for secure document retrieval
Prompt Flow governance for model evaluation and drift detection

**5. Industry Relevance**
BankingSLM addresses critical industry needs:
Regulatory compliance
Secure AI adoption
Reduction of manual review cycles
Faster decisioning in lending and payments
Standardized AI governance
It aligns with U.S. national priorities in AI safety, cybersecurity, and critical infrastructure modernization.

**6. Impact**
Adopted in State Street’s modernization roadmap
Reduced manual review time by 30–40% in pilot workflows
Enabled standardized AI governance across multiple business units
Provided reusable patterns for global banking clients

**7. Artifacts**
Architecture diagrams
Prompt Flow pipelines
RAG integration patterns
Evaluation frameworks
Governance templates

