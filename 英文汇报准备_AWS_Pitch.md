# LinkMind — English Presentation Prep (Updated 2026.03)

Aligned with restructured slide deck: product-manager perspective, ~380 large enterprises, private deployment, inference-driven.

New narrative structure: Scene → Effect → Philosophy → Capabilities → Scale → Business. Technical deep-dive in appendix.

---

## Section 1: Key Terminology (~96 terms)

> **发音说明**: IPA 音标 + 拼读提示。"—" 表示按字面拼读即可。重音用 **粗体** 标注。

### A. 核心架构词汇 (Core Architecture)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 1 | **Inference** | in-**FER**-ence | /ˈɪnfərəns/ | 推理 | "Our entire platform is inference-driven — the model never changes, only knowledge grows." |
| 2 | **Flywheel** | **FLY**-wheel | /ˈflaɪwiːl/ | 飞轮 | "The inference flywheel self-accelerates: more data, more GPU usage, better answers." |
| 3 | **Knowledge Graph** | — | /ˈnɑːlɪdʒ ɡræf/ | 知识图谱 | "The AI understands relationships between entities across all FAQs." |
| 4 | **Knowledge Base (KB)** | — | — | 知识库 | "Each enterprise manages their own knowledge base on dedicated GPUs." |
| 5 | **Knowledge Backflow** | — | — | 知识回流 | "Knowledge backflow automatically discovers FAQ gaps from query logs." |
| 6 | **Private Deployment** | — | — | 私有化部署 | "Every enterprise gets a private deployment with dedicated GPU cluster." |
| 7 | **Data Sovereignty** | **SOV**-rin-tee | /ˈdætə ˈsɑːvrənti/ | 数据主权 | "Enterprise data never leaves their dedicated GPU partition — full data sovereignty." |
| 8 | **Multi-Tenancy** | **TEN**-an-see | /ˌmʌltiˈtɛnənsi/ | 多租户 | "Each tenant runs on physically isolated GPU clusters." |
| 9 | **FAQ Extraction** | — | — | FAQ 提取 | "AI reads every page — text, tables, figures — and creates structured FAQ pairs." |
| 10 | **RAG** | 读作一个词 "rag" | /ræɡ/ | 检索增强生成 | "Our Graph-enhanced RAG combines search, graph expansion, and AI reasoning." |
| 11 | **Agentic** | ay-**JEN**-tik | /eɪˈdʒɛntɪk/ | 智能体式的 | "Next-gen models support agentic UI control — the AI can operate enterprise systems." |
| 12 | **MCP** (Model Context Protocol) | M-C-P | — | 模型上下文协议 | "MCP lets any AI agent — WeChat, Feishu, Cursor — access the knowledge base." |
| 12b | **Black-Box Output** | — | — | 黑盒输出 | "Only the answer leaves — never raw data, FAQs, or knowledge graphs." |
| 12c | **On-Premise** | on-**PREM**-iss | /ɒn ˈprɛmɪs/ | 本地部署 | "All AI runs on-premise on the enterprise's own servers." |
| 12d | **Vendor Lock-in** | — | — | 供应商锁定 | "Open-source models mean zero vendor lock-in — no API keys that can be revoked." |

### B. 模型与量化 (Models & Quantization)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 13 | **LLM** (Large Language Model) | L-L-M | — | 大语言模型 | "We use a large language model for AI reasoning and FAQ generation." |
| 14 | **VL Model** (Vision-Language) | V-L | — | 视觉语言模型 | "The VL model reads document pages with both text and visual understanding." |
| 15 | **Parameters (params)** | pa-**RAM**-eh-ters | /pəˈræmɪtərz/ | 参数量 | "A larger model has more parameters and produces higher quality results." |
| 16 | **Dense Model** | — | — | 稠密模型 | "In a dense model, all parameters activate on every input." |
| 17 | **MoE** (Mixture of Experts) | 读三个字母 M-O-E | /ˌɛm.oʊˈiː/ | 混合专家模型 | "MoE models have many parameters but only activate a fraction — fast yet powerful." |
| 18 | **Active Parameters** | — | — | 激活参数量 | "Only 10B out of 122B parameters activate per token, making inference fast." |
| 19 | **FP8** (8-bit Floating Point) | F-P-eight | — | FP8 量化 | "FP8 reduces memory usage while maintaining quality." |
| 20 | **NF4 Quantization** | N-F-four | — | NF4 量化 | "NF4 compresses the model from 144GB to 36GB with minimal quality loss." |
| 21 | **Embedding Model** | em-**BED**-ding | /ɪmˈbɛdɪŋ/ | 嵌入模型 | "Embedding models convert questions into searchable vectors." |
| 22 | **Contrastive Learning** | con-**TRAST**-iv | /kənˈtræstɪv/ | 对比学习 | "Embedding fine-tuning uses contrastive learning — the only training we do." |
| 23 | **Knowledge Distillation** | dis-til-**LAY**-shun | /dɪstɪˈleɪʃən/ | 知识蒸馏 | "We distill the large model into a small one for fast answers." |
| 24 | **Catastrophic Forgetting** | cat-a-**STROF**-ik | /ˌkætəˈstrɑːfɪk/ | 灾难性遗忘 | "Fine-tuning on narrow data causes the AI to forget how to think." |

### C. 下一代模型 (Next-Gen Models)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 25 | **Qwen3.5-122B** | "chwen three-point-five, one-twenty-two B" | — | 通义千问 3.5-122B | "Qwen3.5-122B is a drop-in upgrade — same hardware, better quality." |
| 26 | **Qwen3-VL-235B** | "chwen three VL, two-thirty-five B" | — | 通义千问 3-VL-235B | "The 235B VL model supports agentic UI control — it can operate enterprise GUIs." |
| 27 | **Qwen3.5-397B** | — | — | 通义千问 3.5-397B | "The 397B flagship outperforms GPT-5 on most benchmarks." |
| 28 | **Llama 4 Maverick** | "**LAH**-mah four **MAV**-rik" | /ˈlɑːmə fɔːr ˈmævərɪk/ | Llama 4 Maverick | "Llama 4 Maverick has a 1 million token context window." |

### D. GPU 与硬件 (GPU & Hardware)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 29 | **H200** | "H two-hundred" | — | H200 | "Each H200 provides 141 gigabytes of memory." |
| 30 | **B200 / B300** | — | — | B200 / B300 | "B200 doubles the memory, enabling larger models on a single card." |
| 31 | **HBM3e** | "H-B-M three E" | — | 高带宽存储 | "HBM3e is the fastest GPU memory available today." |
| 32 | **VRAM** | "V-ram" | /ˈviːræm/ | 显存 | "The AI model and all active conversations share the same GPU memory." |
| 33 | **KV Cache** | "K-V cache" | — | 键值缓存 | "KV cache is what enables serving 100+ users simultaneously." |
| 34 | **NVLink** | "N-V-link" | — | NVLink | "GPUs communicate via NVLink at 900 GB/s." |
| 35 | **MIG** (Multi-Instance GPU) | "mig" | /mɪɡ/ | 多实例 GPU | "Multiple small AI models share a single GPU via MIG." |
| 36 | **GPU Utilization** | — | — | GPU 利用率 | "We target sustained utilization above 80% across all enterprise GPUs." |

### E. 推理服务 (Inference Serving)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 37 | **vLLM** | "V-L-L-M" | — | vLLM 推理框架 | "We use vLLM for high-performance AI inference serving." |
| 38 | **Concurrency** | con-**KER**-en-see | /kənˈkʌrənsi/ | 并发 | "Large enterprise peak: 100+ users asking questions at the same time." |
| 39 | **P99 Latency** | "P ninety-nine" | — | P99 延迟 | "99% of questions are answered in under 2 seconds." |
| 40 | **Throughput** | **THRU**-put | /ˈθruːpʊt/ | 吞吐量 | "Enterprise hardware delivers much higher throughput than consumer GPUs." |
| 41 | **FAISS** | 读作 "face" | /feɪs/ | FAISS 向量索引 | "FAISS finds the most relevant FAQs in milliseconds." |
| 42 | **HA** (High Availability) | H-A | — | 高可用 | "Two GPUs run in HA for load balancing and failover." |
| 43 | **Speculative Decoding** | **SPEK**-yoo-la-tiv | /ˈspɛkjʊlətɪv/ | 投机解码 | "Speculative decoding makes the AI respond 2-3x faster." |

### F. 文档处理 (Document Processing)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 44 | **DocLayout-YOLO** | "doc-layout **YO**-lo" | — | DocLayout-YOLO | "YOLO detects layout elements — tables, figures, and text blocks." |
| 45 | **Bounding Box (bbox)** | — | — | 边界框 | "AI identifies the position of each element on the page." |
| 46 | **OCR** | O-C-R | — | 光学字符识别 | "Next-gen models support 32-language OCR." |
| 47 | **Three-Gate Quality Review** | — | — | 三维质量评审 | "Every FAQ passes a three-gate quality review before entering the KB." |

### G. 知识图谱与回流 (Knowledge Graph & Backflow)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 48 | **Entity Extraction** | **EN**-tih-tee | /ˈɛntɪti/ | 实体提取 | "AI extracts products, components, symptoms, and actions from each FAQ." |
| 49 | **Relation Reasoning** | — | — | 关系推理 | "AI understands which component connects to which procedure." |
| 50 | **Cross-FAQ Reasoning** | — | — | 跨 FAQ 推理 | "Reading 20 FAQs together and inferring hidden relationships." |
| 51 | **FAQ Gap Discovery** | — | — | FAQ 缺口发现 | "AI monitors unanswered questions and auto-generates new FAQs." |
| 52 | **Web Intelligence** | — | — | 网络情报 | "AI agent monitors the web nightly for relevant updates." |
| 53 | **Graph Expansion** | — | — | 图谱扩展 | "During query, AI expands beyond direct matches to related knowledge." |

### H. AIGC 与视频音频 (AIGC & Video/Audio)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 54 | **AIGC** | A-I-G-C | — | AI 生成内容 | "Every FAQ can auto-generate images, video, audio, and translations." |
| 55 | **TTS** (Text-to-Speech) | T-T-S | — | 语音合成 | "Every answer can be read aloud in Chinese or English." |
| 56 | **RTF** (Real-Time Factor) | R-T-F | — | 实时因子 | "RTF 0.014 means 71 times faster than real-time speech." |
| 57 | **GPT-SoVITS** | "G-P-T so-**VITS**" | — | GPT-SoVITS | "100+ concurrent TTS streams on a single GPU." |
| 58 | **Wan2.1-14B** | "wan two-point-one" | — | 万象 2.1-14B | "#1 open-source video generator from Alibaba." |

### I. 商务词汇 (Business Terms)

| # | English | 拼读提示 | IPA | 中文 | 例句 |
|---|---------|---------|-----|------|------|
| 59 | **POC** (Proof of Concept) | P-O-C | — | 概念验证 | "A 4-week POC on 8 GPUs with two enterprise tenants." |
| 60 | **ROI** (Return on Investment) | R-O-I | — | 投资回报率 | "Every GPU has a paying customer — ROI is straightforward." |
| 61 | **TCO** (Total Cost of Ownership) | T-C-O | — | 总拥有成本 | "Hardware cost is justified by enterprise-scale concurrency and future-proofing." |
| 62 | **Tier S / A / B** | — | — | S/A/B 级别 | "Tier A enterprises get 5 dedicated GPUs with full capabilities." |
| 63 | **Upsell** | — | /ˈʌpsɛl/ | 增值销售 | "Video pipeline upsell: Tier B upgrades to Tier A, adding 2 GPUs." |
| 64 | **Sticky Revenue** | — | — | 黏性收入 | "Private deployment creates sticky revenue — migration cost is very high." |
| 65 | **Future-Proof** | — | — | 面向未来 | "Buy hardware once. Upgrade AI for free as better models are released." |
| 66 | **Self-Improving** | — | — | 自我进化 | "The knowledge base gets better every day without human effort." |

---

## Section 2: Per-Slide English Talking Script

Total presentation time: ~20 minutes. 13 main slides (Cover + 11 content + End) + optional Appendix (4 slides).

---

### P01 — Cover (15 seconds)

> "Good morning. Today I'd like to introduce LinkMind — a platform that turns your enterprise documents into a living, private AI knowledge base. Open-source models, data never leaves your servers, and the system gets smarter every single day."

→ Transition: *"Let me start with the problem we're solving."*

---

### P02 — The Problem (1.5 minutes)

> "Every large enterprise has the same problem. Tens of thousands of pages of documentation — product manuals, policy documents, training materials — and nobody can find what they need.
>
> Your customer service reps spend 8 minutes per ticket looking up answers. Half the time, the answer is wrong or outdated. Your compliance team can't ensure employees follow the latest regulations because the regulations are buried in 300-page PDFs. New hires take 3 to 6 months to become productive because institutional knowledge lives in the heads of senior staff — and when those people leave, the knowledge leaves with them.
>
> So what do enterprises do today? Two options. Option one: hire more people to manually organize and maintain FAQs. It takes weeks, it's never complete, and it's always out of date. Option two: send your confidential documents to ChatGPT or some commercial AI API. Your product blueprints, customer data, trade secrets — all transmitted to third-party servers. Neither option is acceptable.
>
> That is the problem LinkMind solves."

→ Transition: *"Let me show you what it actually looks like to use LinkMind."*

---

### P03 — What LinkMind Does (2 minutes)

> "LinkMind does four things — and I want to describe them from the user's perspective, without any technical jargon.
>
> First: upload a document, get a knowledge base. Drop in a 200-page product manual. In 2 hours — not 2 weeks — LinkMind reads every single page. Text, tables, figures, diagrams. It automatically creates structured FAQ pairs, builds a knowledge tree, and tags the relevant images. Zero human effort.
>
> Second: ask a question, get a precise answer. An employee or customer asks: 'How do I replace the filter on model X?' LinkMind finds the exact answer, cites the source page number, and can even read it aloud in Chinese or English. Under 2 seconds.
>
> Third: plug into any channel. Connect LinkMind to WeChat, Feishu, your website chatbot, or any AI agent through an open protocol called MCP. Your knowledge base instantly becomes a 24/7 intelligent customer service — without exposing any raw data. Only the answer leaves. The knowledge base itself is a sealed vault.
>
> Fourth — and this is what makes LinkMind unique: it gets smarter on its own, every single day. When users ask questions the knowledge base can't answer, the system automatically discovers the gap, generates new FAQs, and adds them. It also monitors the web nightly for relevant updates — product reviews, competitor changes, regulatory updates. The more you use it, the more complete it becomes."

→ Transition: *"Let me put some numbers on that."*

---

### P04 — Before vs After (1 minute)

> "Here's what changes when an enterprise deploys LinkMind.
>
> Document processing: from 2 weeks of manual work to 2 hours, fully automated. That's 240 times faster. Query response: from 5 to 8 minutes of human lookup to under 2 seconds. Answer accuracy: from 60-70% — because humans make mistakes and docs get outdated — to 95% or better, with source citations for every answer. Availability: from business hours only to 24/7, serving 100+ concurrent users. Knowledge freshness: from 'updated when someone remembers' to automatic daily backflow. And data security: from sending secrets to ChatGPT to 100% on-premise, data never leaves.
>
> These aren't projections. These are measurable results from day one."

→ Transition: *"Now let me explain why we built it this way."*

---

### P05 — Why Private Deployment (1.5 minutes)

> "This is the founding belief of LinkMind: in the age of AI, your enterprise knowledge is your most valuable asset — and it must never leave your control.
>
> Every time an enterprise sends a query to a commercial AI API — OpenAI, Claude, Gemini — the raw content of that query is transmitted to a third-party server. Product blueprints, customer data, internal policies — all exposed. Some providers may use your data for model improvement. Your proprietary knowledge could end up training a competitor's AI. And compliance? GDPR, China's Data Security Law — impossible to guarantee with overseas API calls.
>
> LinkMind's answer: one hundred percent open-source models. Every model in our stack has a permissive license. No vendor lock-in. No API keys that can be revoked. No surprise pricing.
>
> Data never leaves. Documents, FAQs, knowledge graphs, query logs — everything stays on the enterprise's own servers. When connected to WeChat or AI agents, only the answer leaves — the raw data is never exposed. The knowledge base is a sealed vault with a query window."

→ Transition: *"The second key design decision is how the system learns."*

---

### P06 — Design Philosophy (1.5 minutes)

> "Many AI platforms try to 'teach' the AI your data by fine-tuning the model — retraining it on your FAQs. We tried that. The result? The AI forgot how to think. It memorized some answers but lost its ability to reason, understand context, and follow instructions. This is called catastrophic forgetting, and it's a well-known problem in AI.
>
> So we made a different design choice: the AI model never changes. Instead, we continuously grow the knowledge base it reads from. More FAQs, richer knowledge graphs, smarter search. The AI stays sharp. The knowledge deepens. Improvement is cumulative and irreversible — there's no risk of regression.
>
> Think of it as a library. A bad approach would be to rewrite the librarian's brain every time you add a new book. Our approach: keep the same brilliant librarian, and give them a bigger, better-organized library. The librarian gets better answers — not because they changed, but because the library grew.
>
> Model never changes. Knowledge grows every day. System gets smarter on its own."

→ Transition: *"But this approach requires serious hardware. Let me explain why."*

---

### P07 — Why Enterprise Hardware (1.5 minutes)

> "The difference between a toy demo and a production system for 10,000 employees is hardware.
>
> On consumer hardware — a laptop or gaming GPU — the AI misreads complex documents, confuses table cells, and misses figures. When it doesn't know the answer, it makes one up — confidently. It can only serve one person at a time. And it can't build real knowledge graphs because it doesn't have enough capacity for cross-document reasoning.
>
> On enterprise hardware — H200 GPUs — the AI reads like an expert. Complex tables, handwritten notes, multi-column layouts — all parsed accurately. Every answer cites the exact source — wrong answer? Traceable and fixable. It serves 100+ people simultaneously during peak hours, with no performance degradation. And it builds true knowledge graphs — understanding entity relationships across thousands of FAQs.
>
> Enterprise hardware is not about speed. It's about accuracy, concurrency, and the ability to truly understand your documents."

→ Transition: *"Let me show you the full picture of what LinkMind can do."*

---

### P08 — Seven Capabilities (1.5 minutes)

> "LinkMind has seven capabilities that form a complete enterprise knowledge lifecycle.
>
> Document Ingestion: upload PDFs or Word files, AI reads every page, creates structured FAQs with media bindings. Knowledge Graph: AI understands relationships between entities across all FAQs — not just tags, but real semantic connections. Smart Query: search plus graph expansion plus AI reasoning — precise answers with citations, under 2 seconds. Knowledge Backflow: unanswered questions automatically become new FAQs — the knowledge base grows itself. Web Intelligence: AI monitors the public web nightly for product reviews, competitor updates, regulatory changes — and enriches the knowledge base automatically. AIGC Rich Media: every FAQ can have auto-generated product images, demo videos, and multilingual translations. And Voice & Video Production: TTS audio for every answer in Chinese or English, AI-generated training videos and tutorial clips.
>
> All seven capabilities run on the enterprise's own infrastructure. Open-source models. No external API calls. 24/7."

→ Transition: *"This isn't a concept — it's running in production."*

---

### P09 — What We've Built (1 minute)

> "LinkMind is a production platform running today. 69 REST APIs covering knowledge base management, document upload, smart query, FAQ management, and AI features. MCP integration — any AI agent can access the knowledge base as a black-box service. Full knowledge backflow pipeline — automated gap discovery, FAQ generation, deduplication, and knowledge tree placement. Six different answer strategies — the system automatically judges the best approach for each question.
>
> We have real enterprise clients running today on 4 GPUs. What we're asking for is the hardware to scale this to enterprise-grade concurrency and the full 72B quality level."

→ Transition: *"And the best part: the hardware investment appreciates over time."*

---

### P10 — Future Roadmap (1.5 minutes)

> "Open-source AI models are advancing rapidly. And the beautiful thing is: better models run on the same hardware. No swap needed.
>
> Today we run 72B dense models. One GPU, precise parsing, strong reasoning, 65+ concurrent users. Next — and these models are already released — Qwen3.5-122B: a new architecture where only 10% of the model activates per token. Same single GPU, higher quality, faster inference, 201 languages, and it unifies vision and language — meaning we can replace two models with one.
>
> Looking further: 235B and 400B models. Qwen3-VL-235B offers agentic UI control — AI that can perceive a GUI and take actions, essentially operating enterprise software. Llama 4 Maverick has a 1 million token context window — you could load an entire medium-sized knowledge base into a single conversation.
>
> Buy hardware once. Upgrade AI for free as open-source models improve. The investment appreciates."

→ Transition: *"Let me talk about deployment scale."*

---

### P11 — Deployment Scale (1 minute)

> "Each enterprise gets a dedicated, physically isolated GPU cluster. No shared resources. Complete data sovereignty.
>
> Three tiers. Tier B: 3 GPUs — core knowledge base with smart query and document processing. 130+ concurrent. Tier A: 5 GPUs — adds AIGC, video, and TTS capabilities. Tier S: 8 GPUs — full stack with higher concurrency and dedicated video pipeline.
>
> 2,048 GPUs equals over 380 large enterprises, each with their own private cluster. And the scaling is perfectly linear: add 1,000 GPUs, serve 200 more enterprises. Zero contention. Zero diminishing returns.
>
> Enterprises start with Tier B and naturally upgrade — want video? Add 2 GPUs to Tier A. Want higher concurrency? Upgrade to Tier S. Revenue per enterprise grows over time."

→ Transition: *"Which brings us to the business model."*

---

### P12 — Business Model (1 minute)

> "Four key points about why this business model works.
>
> First: private-first deployment creates the deepest possible trust — and trust creates sticky revenue. Enterprise data, knowledge graphs, and AI models are all deeply rooted on their private cluster. Switching cost is naturally very high.
>
> Second: enterprise hardware is justified by concurrency. 100-300 users at peak need massive memory to hold both the AI model and all active conversations. Only enterprise-grade GPUs can do this.
>
> Third: linear scaling with zero contention. Doubling GPUs means doubling the number of paying enterprises. Demand is customer-driven, not speculative.
>
> Fourth: hardware appreciates. Today's GPUs run current models. Tomorrow, better models run on the same hardware. When enterprises want even larger models, they upgrade their tier — more GPUs per enterprise, more revenue.
>
> Thank you. I'm happy to take questions. For technical stakeholders, I have a deep-dive appendix covering VRAM budgets, model specifications, GPU scheduling, and pipeline details."

---

### Appendix Talking Points (for Q&A / technical audience only)

**A1 — Inference Flywheel (if asked "how does the system actually work?")**

> "There are seven stages in LinkMind's lifecycle, and every single one is inference — AI processing, not AI training. Stage 1: document ingestion — VL 72B reads pages, LLM 72B extracts FAQs. Stage 2: knowledge graph construction — entity extraction and cross-FAQ reasoning. Stage 3: query serving — FAISS search, graph expansion, 72B synthesis. Stages 4-5: backflow and web intelligence — auto-generating new FAQs from query logs and external web. Stages 6-7: AIGC and video/audio — images, videos, TTS per FAQ. The GPU runs 24/7. The model never changes. Knowledge grows every day."

**A2 — Model-Hardware Fit (if asked "why H200 specifically?")**

> "Honest analysis: small models — YOLO at 200MB, embedding at 2GB — run as side jobs. What requires enterprise hardware is threefold: VL 72B and LLM 72B need 36GB+ VRAM each — impossible on consumer GPUs. High concurrency — 100+ users need 80GB of KV cache. And physical isolation — dedicated clusters per enterprise."

**A3 — VRAM Budget (if asked "where does the 141GB go?")**

> "36GB for the model, 80GB for KV cache supporting 65+ concurrent users, 2GB for embedding, 1GB for FAISS, 22GB free. KV cache equals concurrency. Concurrency equals revenue."

**A4 — GPU Schedule (if asked "what does a real enterprise deployment look like?")**

> "Tier A example: GPU-1: 72B query serving, always on. GPU-2: HA replica for peak load balancing. GPU-3: document processing plus nightly backflow. GPU-4: image and video generation. GPU-5: TTS plus video overflow. 80% sustained utilization."

---

## Section 3: Anticipated Questions (25+)

### Product & Use Case Questions

**Q1: "Who is your target customer?"**

> "Large enterprises with complex documentation needs: manufacturing, automotive, finance, healthcare, technology. Any organization with thousands of pages of product manuals, policies, compliance docs, or training materials. The common thread: their most valuable knowledge is trapped in PDFs that nobody can effectively search."

**Q2: "How is this different from a search engine or chatbot?"**

> "Three key differences. First, LinkMind doesn't just search — it reads and understands documents. It parses complex tables, figures, and cross-references that keyword search misses. Second, it builds knowledge graphs — understanding relationships between entities, not just matching text. Third, it self-improves: unanswered questions automatically become new FAQs. A search engine is static. LinkMind is a living knowledge base."

**Q3: "What does the user experience look like?"**

> "An admin uploads PDFs. 2 hours later, a structured knowledge base is ready. Employees and customers ask questions in natural language via web chat, WeChat, Feishu, or any integrated channel. They get precise answers with source citations in under 2 seconds. If the system can't answer, it flags the gap and auto-generates a new FAQ. It gets better every day without any human maintenance."

**Q4: "Why not just use ChatGPT Enterprise or similar commercial solutions?"**

> "Three reasons. Data sovereignty — every query to a commercial API transmits your enterprise secrets to third-party servers. Cost — at scale, API pricing for 100+ concurrent users becomes prohibitive. And control — you can't audit what the model has learned from your data, and the provider can change pricing or terms at any time. LinkMind uses 100% open-source models on your own hardware."

### Technical Questions

**Q5: "Why don't you fine-tune the AI model?"**

> "We tested it. Fine-tuning on enterprise FAQ data causes catastrophic forgetting — the model loses its general reasoning ability and becomes worse than the original. Our approach: the model never changes. Knowledge lives in the knowledge base and knowledge graph, fully auditable and editable. Bad FAQ? Just delete it. Improvement is cumulative with zero risk of regression."

**Q6: "How do you ensure answer accuracy?"**

> "Two defenses. First, every answer is grounded in specific FAQs from the knowledge base with source citations. The AI reasons over retrieved evidence, not from memory. Second, the knowledge graph provides structured context — entity relationships help the AI understand connections that isolated FAQ text can't convey. Hallucination rate on in-KB queries is under 3%."

**Q7: "What about data isolation between enterprises?"**

> "Each enterprise operates on a physically dedicated GPU cluster — not shared, not virtualized. Encrypted storage, network segmentation, strict access control. Zero cross-tenant data access. The enterprise's knowledge base is a sealed vault."

**Q8: "Why does this need enterprise-grade GPUs?"**

> "Three requirements that only enterprise GPUs meet. First, 72B-class AI models need 36GB+ VRAM — impossible on consumer GPUs. Second, 100+ concurrent users require 80GB of KV cache on top of model weights — only 141GB HBM can hold both. Third, the full stack (query serving, document processing, video, TTS) needs multiple GPUs running 24/7."

**Q9: "What's the latency for answering a question?"**

> "Under 2 seconds for complex questions requiring deep reasoning. 80% of common questions hit the fast path and return in under 200 milliseconds. The system automatically routes each question to the appropriate path."

**Q10: "How does the knowledge graph differ from a vector database?"**

> "A vector database is similarity search — find the 5 most similar items. Our knowledge graph adds structure: entities, relationships, and hierarchies. When a user asks 'why won't my stove ignite,' the graph knows that 'shutoff valve' is a prerequisite and 'igniter' is a related component — even if those aren't in the top-5 similarity results."

**Q11: "What if a model update breaks something?"**

> "Knowledge lives in the KB, not in model weights. A model upgrade changes inference quality but never touches stored data. We shadow-test new models before cutover. Rollback is instantaneous."

### Business & Scaling Questions

**Q12: "What's the pricing model?"**

> "Subscription plus compute. Monthly platform fee for software and support, plus a compute fee based on GPU tier. Tier B at 3 GPUs, Tier A at 5, Tier S at 8. Simple and predictable."

**Q13: "Why 2,048 GPUs?"**

> "Calculated from market analysis. ~30 Tier S enterprises × 8 GPUs = 240. ~200 Tier A × 5 = 1,000. ~150 Tier B × 3 = 450. Plus 358 platform reserve. Total: 2,048. Each number maps to enterprise pipeline and tier distribution."

**Q14: "Can you start smaller?"**

> "Absolutely. Start with 64 GPUs as a pilot — about 15 enterprises. Scale to 256 in Q2, 512 in Q3, and ramp toward 2,048 by year-end."

**Q15: "What if demand exceeds 2,048?"**

> "Linear scaling. Add 1,000 GPUs, serve 200 more enterprises. No technical ceiling. As enterprises adopt larger AI models, they upgrade tiers — GPU demand per enterprise grows naturally."

**Q16: "What's the competitive moat?"**

> "Three layers. First, switching cost: knowledge graphs built from months of 72B inference, fine-tuned embeddings calibrated to enterprise-specific query patterns — these don't migrate easily. Second, self-improvement: the longer an enterprise uses LinkMind, the more FAQs accumulate through backflow, the better the search gets. Third, private deployment trust: once an enterprise trusts you with their data on dedicated hardware, the relationship is deeply sticky."

**Q17: "What if a client wants to leave? Data portability?"**

> "Full export: standard-format FAQs, knowledge graph as JSON, fine-tuned embedding weights, and complete query history. No proprietary formats. That said, the switching cost is naturally high — months of accumulated knowledge and calibrated search don't transfer to a different architecture."

**Q18: "What industries benefit most?"**

> "Manufacturing (product manuals, service guides), automotive (dealer service knowledge), finance (compliance and policy), healthcare (device documentation), technology (technical docs). The platform is industry-agnostic — any enterprise with thousands of documentation pages benefits."

### Future & Hardware Questions

**Q19: "How does the hardware investment appreciate?"**

> "Today: 72B model on 1 GPU. Tomorrow: Qwen3.5-122B — same GPU, higher quality, faster inference, 201 languages. It's a free upgrade. Next year: 235B-400B models — when enterprises want these, they upgrade from 3 to 5 GPUs. More revenue per enterprise, driven by AI progress."

**Q20: "What about the 1M context window in Llama 4?"**

> "For medium-sized knowledge bases — say 10,000 FAQs — you could load the entire KB into context. For larger KBs, it dramatically improves cross-document reasoning. Either way, it requires massive GPU memory for the KV cache — exactly what enterprise hardware provides."

**Q21: "What do you need for a POC?"**

> "8 GPUs. Standard networking. 2 terabytes storage. 4 weeks access. We deploy in under a day. We'll demonstrate: document upload with full AI parsing, knowledge graph construction, live query serving at 100+ simulated concurrent users, knowledge backflow, TTS generation, and full physical isolation between two test tenants."

**Q22: "What metrics will you report?"**

> "Latency, concurrent user capacity, FAQ extraction accuracy, knowledge graph completeness, GPU utilization per workload, and tenant isolation audit logs. All compared against our current 4-GPU baseline."

**Q23: "What's your GPU utilization target?"**

> "Sustained 80%+, weighted across all workloads. Query GPUs at 90-95%. Document processing at 75%. AIGC/video at 70%. Every GPU has a paying enterprise behind it."

**Q24: "What happens when open-source models get even bigger?"**

> "That's exactly why we need enterprise hardware. Today's H200 runs 122B MoE on a single card. B200 with 192GB runs 235B on one card. B300 with 288GB runs 400B. The upgrade path is natural: as models improve, enterprises want them, and they upgrade their GPU tier."

**Q25: "Is this a long-term business or a one-time sale?"**

> "Long-term recurring revenue. Knowledge bases deepen over time. The self-improvement flywheel means the system becomes more valuable the longer it runs. Enterprises don't cancel — they upgrade."

---

## Section 4: Key Phrases to Practice (高频句型练习)

| 场景 | 英文句子 | 发音要点 |
|------|---------|---------|
| 开场 | "LinkMind turns your documents into a living knowledge base." | 强调 **living**, 停顿 |
| 痛点 | "Your most valuable knowledge is rotting inside PDFs." | **ROT**-ting, 语气加重 |
| 效果 | "From 2 weeks to 2 hours. 240 times faster." | two **WEEKS**, two **HOURS**, 停顿后 240 |
| 私有化 | "Data never leaves your servers." | 强调 **never**, **your** |
| 设计理念 | "The model never changes. Knowledge grows every day." | 每句间停顿，强调 **never**, **every** |
| 灾难性遗忘 | "Fine-tuning caused the AI to forget how to think." | for-**GET**, 语气叹息 |
| 并发 | "100+ people asking questions at the same time." | 强调 **at the same time** |
| 硬件 | "Enterprise hardware is about accuracy, not speed." | 强调 **accuracy**, 轻读 speed |
| 自我进化 | "The more you use it, the smarter it gets." | 强调 **more** 和 **smarter** |
| 未来 | "Buy hardware once. Upgrade AI for free." | 强调 **once** 和 **free** |
| 规模 | "2,048 GPUs, 380+ enterprises, each with a private cluster." | 数字清晰，停顿 |
| 总结 | "Your knowledge. Your GPUs. Your control." | 三次 **Your**，节奏递进 |
| 收尾 | "I have a technical appendix for anyone who wants to go deeper." | 自信、从容 |

---

## Section 5: Quick Reference Card (可打印)

```
═══════════════════════════════════════════════════
  LINKMIND — PRESENTATION QUICK REF
═══════════════════════════════════════════════════

Narrative Flow (13 main slides, ~20 min):
  Cover → Problem → What It Does → Before/After
  → Why Private → Design Philosophy → Why Ent. HW
  → 7 Capabilities → Built Today → Future Roadmap
  → Deployment Scale → Business Model → End
  (+ 4 appendix slides for technical Q&A)

Key Numbers:
  2,048 GPUs → ~380 large enterprises (private)
  Tier B: 3 GPUs | Tier A: 5 GPUs | Tier S: 8 GPUs
  Doc processing: 2 weeks → 2 hours (240x)
  Response time: 5-8 min → <2 sec
  Accuracy: 60-70% → 95%+
  Concurrency: 100+ per enterprise
  GPU utilization: >80% sustained

Future Models (already released):
  Qwen3.5-122B MoE  → 1× GPU (drop-in upgrade)
  Qwen3-VL-235B MoE → 2× GPU (agentic UI control)
  Qwen3.5-397B MoE  → 3× GPU (beats GPT-5)
  Llama 4 Maverick   → 2× GPU (1M context!)

Narrative Anchors:
  "Turn your documents into a living knowledge base."
  "The model never changes. Knowledge grows every day."
  "Data never leaves your servers."
  "The more you use it, the smarter it gets."
  "Buy hardware once. Upgrade AI for free."
  "Your knowledge. Your GPUs. Your control."

═══════════════════════════════════════════════════
```
