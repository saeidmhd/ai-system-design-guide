# 🧠 راهنمای طراحی سیستم‌های هوش مصنوعی
### مرجع کامل مصاحبه و محیط تولید — نسخه‌ی فارسی

<p align="center">
  <a href="https://saeidmhd.github.io/ai-system-design-guide/"><img src="https://img.shields.io/badge/Read%20Online-Persian%20Site-7C3AED?style=for-the-badge&logo=bookstack&logoColor=white" alt="Read online"></a>
  <a href="https://github.com/saeidmhd/ai-system-design-guide"><img src="https://img.shields.io/badge/Follow%20on%20GitHub-saeidmhd-181717?style=for-the-badge&logo=github" alt="Follow on GitHub"></a>
  <a href="https://github.com/saeidmhd/ai-system-design-guide"><img src="https://img.shields.io/badge/%E2%AD%90%20%D8%A7%D8%B3%D8%AA%D8%A7%D8%B1%D9%87%20%D8%A8%D8%AF%D9%87%DB%8C%D8%AF-7C3AED?style=for-the-badge" alt="Star this repo"></a>
  <a href="https://github.com/ombharatiya/ai-system-design-guide"><img src="https://img.shields.io/badge/Original%20Repo-ombharatiya-1F2937?style=for-the-badge&logo=github" alt="Original repository"></a>
</p>
<p align="center">
  <sub>🇮🇷 ترجمه و نگهداری نسخه‌ی فارسی: <b><a href="https://github.com/saeidmhd">@saeidmhd</a></b> · 📦 محتوای اصلی: <b><a href="https://github.com/ombharatiya">Om Bharatiya</a></b> (مجوز MIT)</sub>
</p>

<p align="center">
  <a href="https://github.com/saeidmhd/ai-system-design-guide/commits/main"><img src="https://img.shields.io/github/last-commit/saeidmhd/ai-system-design-guide?label=updated&color=blue" alt="Last commit"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"></a>
  <a href="#-مشارکت"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  <a href="https://github.com/saeidmhd/ai-system-design-guide"><img src="https://img.shields.io/github/stars/saeidmhd/ai-system-design-guide?style=social" alt="Stars"></a>
  <a href="https://github.com/saeidmhd/ai-system-design-guide/issues"><img src="https://img.shields.io/github/issues/saeidmhd/ai-system-design-guide?color=orange" alt="Open issues"></a>
</p>

> **این نسخه‌ی فارسی راهنمای [AI System Design Guide](https://github.com/ombharatiya/ai-system-design-guide) است.** ترجمه و نگهداری آن را من ([@saeidmhd](https://github.com/saeidmhd)) انجام می‌دهم تا مهندسان فارسی‌زبان بتوانند این مرجع را به زبان خودشان بخوانند. محتوا، ساختار و ایده‌های اصلی متعلق به نویسنده‌ی اصلی است؛ برای آخرین نسخه‌ی انگلیسی به [مخزن اصلی](https://github.com/ombharatiya/ai-system-design-guide) سر بزنید.


> **مرجع زنده برای سیستم‌های هوش مصنوعی در محیط تولید.** به‌طور مداوم به‌روز می‌شود. با عمقی مناسب مصاحبه.

راهنمایی عملی و به‌طور مداوم به‌روزشونده درباره‌ی طراحی سیستم‌های هوش مصنوعی، معماری‌های RAG، مهندسی LLM، هوش مصنوعی عاملی (Agentic AI)، پروتکل‌های MCP و A2A و آمادگی برای مصاحبه‌های مهندسی هوش مصنوعی. این راهنما الگوهای محیط تولید، انتخاب مدل، ارزیابی و مطالعه‌ی موردی‌های واقعی از مصاحبه‌های سطح Staff را پوشش می‌دهد.

**تازه‌وارد هستید؟** به [بانک ۲۰۳ سؤالی مصاحبه](00-interview-prep/01-question-bank.md)، [فصل مبانی RAG](06-retrieval-systems/01-rag-fundamentals.md) بروید، یا [LLM مناسب محیط تولید را انتخاب کنید](02-model-landscape/01-model-taxonomy.md).

---

## 📚 ناوبری سریع

| می‌خواهم... | از اینجا شروع کنید |
|--------------|------------|
| **برای مصاحبه آماده شوم** | [بانک سؤالات](00-interview-prep/01-question-bank.md) → [چارچوب‌های پاسخ‌دهی](00-interview-prep/02-answer-frameworks.md) |
| **سریع سیستم‌های هوش مصنوعی را یاد بگیرم** | [سازوکار داخلی LLM](01-foundations/01-llm-internals.md) → [مبانی RAG](06-retrieval-systems/01-rag-fundamentals.md) |
| **معماری RAG مناسب محیط تولید بسازم** | [Chunking](06-retrieval-systems/02-chunking-strategies.md) → [پایگاه‌های داده‌ی برداری (Vector Databases)](06-retrieval-systems/04-vector-databases.md) → [Reranking](06-retrieval-systems/06-reranking-strategies.md) → [RAG در محیط تولید](06-retrieval-systems/14-production-rag-at-scale.md) |
| **بازیابی پیشرفته** | [بازیابی زمینه‌ای](06-retrieval-systems/10-contextual-retrieval.md) → [ColBERT](06-retrieval-systems/11-late-interaction-colbert.md) → [RAG چندوجهی](06-retrieval-systems/12-multimodal-rag.md) |
| **هوش مصنوعی چندمستأجره (multi-tenant) طراحی کنم** | [کنترل دسترسی](12-security-and-access/02-access-control.md) → [مطالعه‌ی موردی](16-case-studies/08-multi-tenant-saas.md) |
| **ایجنت (Agent) بسازم** | [مبانی Agent](07-agentic-systems/01-agent-fundamentals.md) → [MCP و A2A](07-agentic-systems/03-tool-use-and-mcp.md) → [LangGraph](09-frameworks-and-tools/02-langgraph-orchestration.md) |
| **حلقه‌های Agent خودران اجرا کنم** | [مهندسی حلقه](07-agentic-systems/12-loop-engineering.md) (چهار سطح حلقه، شرط خاتمه، بودجه‌بندی، راستی‌آزمایی، loopmaxxing) |
| **ایجنت‌های (Agentهای) استفاده از ابزار و کنترل کامپیوتر** | [چشم‌انداز](17-tool-use-and-computer-agents/01-tool-use-landscape.md) → [OpenClaw](17-tool-use-and-computer-agents/03-openclaw-deep-dive.md) → [ایمنی](17-tool-use-and-computer-agents/07-safety-and-governance.md) |
| **ایجنت‌های (Agentهای) کدنویسی خودکار** | [Claude Code](09-frameworks-and-tools/09-claude-code.md) → [چشم‌انداز OpenCoder](09-frameworks-and-tools/10-opencoderguide.md) |
| **از آشفتگی نسخه‌های فریم‌ورک (Framework) جان سالم به در ببرم** | [پیمایش آشفتگی فریم‌ورک‌ها](09-frameworks-and-tools/12-navigating-framework-churn.md) (آموزش‌های منسوخ، قفل کردن نسخه، آنچه واقعاً باید یاد گرفت) |
| **مدل مناسب را انتخاب کنم (۲۰۲۶)** | [طبقه‌بندی مدل‌ها](02-model-landscape/01-model-taxonomy.md) → [قیمت‌گذاری](02-model-landscape/03-pricing-and-costs.md) |
| **به‌جای فراخوانی چت از مدل تصمیم‌گیری استفاده کنم** | [مدل‌های تصمیم‌گیری و Decision APIها](02-model-landscape/05-decision-models-and-decision-apis.md) (فراخوانی‌های نوع‌دار بله/خیر، انتخاب و امتیاز؛ آستانه‌ها؛ مقایسه‌ی ارائه‌دهندگان) |
| **هوش مصنوعی را در محیط تولید ارزیابی کنم** | [راهنمای ارزیابی هوش مصنوعی (Phoenix/Langfuse)](ai_evals_comprehensive_study_guide.md) → [راهنمای ارزیابی هوش مصنوعی (LangWatch/Langfuse)](ai_evals_complete_guide_langwatch_langfuse.md) |
| **بنچمارک‌ها را درست بخوانم** | [بنچمارک‌ها و جدول‌های رتبه‌بندی](14-evaluation-and-observability/03-benchmarks-and-leaderboards.md) (اشباع، آلودگی، تفاوت harness) |
| **پژوهش‌های پیشرو را دنبال کنم (۲۰۲۶)** | [رادار پژوهش](RESEARCH-RADAR.md) (مقاله‌های پرطرفدار و آنچه باید بعد یاد گرفت) |
| **یک Agent صوتی بسازم** | [Agentهای صوتی بلادرنگ](18-voice-and-audio-agents/01-realtime-voice-agents.md) (pipeline در برابر speech-to-speech در برابر front end دوطرفه‌ی همزمان، تاخیر (Latency)، هزینه به ازای هر دقیقه) → [سؤالات هوش مصنوعی صوتی](00-interview-prep/01-question-bank.md#voice-ai-questions) |
| **بین مدل‌ها مسیریابی کنم / یک Gateway اضافه کنم** | [Gatewayهای هوش مصنوعی و مسیریابی مدل](11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md) (fallback، محدودیت نرخ، LiteLLM) |
| **هزینه‌ی هوش مصنوعی را کنترل کنم** | [FinOps و اقتصاد Token](11-infrastructure-and-mlops/04-finops-and-token-economics.md) (caching، batch، انتساب هزینه، اقتصاد واحد) |
| **با مقررات هوش مصنوعی سازگار شوم** | [حاکمیت و انطباق هوش مصنوعی](13-reliability-and-safety/04-ai-governance-and-compliance.md) (EU AI Act، NIST RMF، آنچه باید پیاده‌سازی کرد) |
| **تصویر، ویدیو و صدا تولید کنم** | [تولید چندوجهی](19-multimodal-generation/01-multimodal-generation.md) (pipelineها، منشأ‌یابی، ارزیابی) |
| **یک مدل استدلالگر آموزش دهم** | [RLVR و GRPO](03-training-and-adaptation/08-rlvr-and-reasoning-models.md) (نحوه‌ی آموزش مدل‌های o-series و R1) |
| **مدل‌ها را به‌صورت محلی اجرا کنم** | [استقرار (Deployment) روی دستگاه و لبه](04-inference-optimization/09-on-device-and-edge-deployment.md) (Ollama در برابر vLLM، کوانتیزاسیون، سخت‌افزار) |
| **ایجنت‌ها (Agentها) را در برابر کرش مقاوم کنم** | [اجرای پایدار](07-agentic-systems/11-durable-execution.md) (replay، exactly-once، Temporal) |
| **ایجنت‌ها را برای ساعت‌ها یا ابزارها را برای دقیقه‌ها اجرا کنم** | [ایجنت‌های طولانی‌مدت و ناهمگام](07-agentic-systems/13-long-running-and-async-agents.md) (فراخوانی ابزار ناهمگام، پنجره‌های پس‌زمینه، خروج‌های مسدودشده) |
| **یک پشته‌ی هوش مصنوعی را ایمن وصله بزنم** | [وصله‌زنی پشته‌ی هوش مصنوعی و پیش‌فرض‌های امن](12-security-and-access/03-patching-and-secure-defaults.md) (ترتیب وصله‌زنی، اصلاحیه‌های اختیاری، آمادگی پساکوانتومی) |
| **لایه‌ی داده را مهندسی کنم** | [مهندسی داده برای هوش مصنوعی](06-retrieval-systems/15-data-engineering-for-ai.md) (ingestion، حذف تکرار، PII، decontamination) |
| **بهترین دوره‌های یادگیری هوش مصنوعی را پیدا کنم** | [دوره‌ها و مسیرهای یادگیری پیشنهادی](COURSES.md) |
| **از نقش فعلی‌ام به هوش مصنوعی گذار کنم** | [راهنمای گذار نقش](TRANSITION_GUIDE.md) |
| **بازار کار هوش مصنوعی در ۲۰۲۶ را بفهمم** | [روندهای بازار کار](00-interview-prep/06-job-market-trends-2026.md) |
| **پاسخ سریع یک سؤال رایج را بگیرم** | [پرسش‌های متداول](00-interview-prep/07-faq.md) (RAG، Agentها، مدل‌ها، ارزیابی، استنتاج (Inference)، حافظه، امنیت) |
| **یک اصطلاح را جست‌وجو کنم** | [واژه‌نامه](GLOSSARY.md) (همه‌ی اصطلاحات تعریف شده‌اند) |

### یک مسیر انتخاب کنید

```mermaid
flowchart TD
    A[New visitor] --> B{Your goal}
    B -->|Interview prep| C[Question Bank]
    B -->|Build RAG| D[RAG Fundamentals]
    B -->|Build agents| E[Agent Fundamentals]
    B -->|Pick a model| F[Model Taxonomy]
    B -->|Evaluate AI| G[AI Evals Guide]
    C --> H[Answer Frameworks]
    D --> I[Chunking + Vector DBs]
    E --> J[MCP and Tool Use]
    F --> K[Pricing 2026]
    G --> L[Phoenix or LangWatch]
```

---

## 🎯 چرا این راهنما

**کتاب‌های چاپی پیش از انتشار منسوخ می‌شوند.** این یک سند زنده است: وقتی مدل‌های جدید منتشر می‌شوند یا الگوها تکامل می‌یابند، این راهنما هم به‌روز می‌شود.

| این راهنما | کتاب‌های چاپی |
|------------|---------------|
| مدل‌های دسامبر ۲۰۲۶ (Claude Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2, GPT-6.3 Astra, GPT-6.2 Astra/Sol, GPT-6.1 Terra, GPT-6 Luna, Gemini 4 Carbon/Neon/Hydrogen, Gemini 3.8 Flash, Grok 4.7, Muse Wonder, Muse Ember 1.1, DeepSeek V4.1-Flash, Amazon Ergo, Mistral Large 4, GLM-5.3, Kimi K3.1 Pro, Qwen4) | گیر کرده روی GPT-4 |
| پروتکل MCP spec 2026-07-28، A2A v1.0.1، مدل‌های تصمیم‌گیری، ایجنت‌های ناهمگام و طولانی‌مدت، OpenClaw، Computer Use، ایجنت‌های صوتی دوطرفه‌ی هم‌زمان، RAG عاملی (Agentic RAG)، ColBERT، سرو MoE | وجود ندارد |
| قیمت‌های واقعی با تاریخ راستی‌آزمایی دسامبر ۲۰۲۶ | همین حالا هم اشتباه است |
| پرسش و پاسخ مصاحبه‌ی سطح Staff (۲۰۳ سؤال تا دسامبر ۲۰۲۶، شامل هوش مصنوعی صوتی و دورهایی از گزارش‌های اخیر داوطلبان) + روندهای بازار کار | سؤالات عمومی |

**انتخاب‌گر سریع مدل (۱۶ دسامبر ۲۰۲۶؛ قیمت‌ها به ازای هر ۱ میلیون Token، امتیازها از Artificial Analysis Intelligence Index v5.0.2 در بیشینه‌ی effort):**

- **پیش‌فرض محیط تولید، ایجنت‌های عمومی و کدنویسی:** مدل GPT-6.2 Sol ($2/$10). امتیاز ۵۷ با هزینه‌ی $1.01 به ازای هر وظیفه‌ی شاخص کسب می‌کند که بهترین کیفیت به ازای هر دلار نزدیک به مرز توانایی است. فراخوانی ابزارهای آن به Responses API نیاز دارد و تلاش `none` و پارامترهای نمونه‌برداری را رد می‌کند.
- **ایجنت‌های کدنویسی روی پشته‌ی Claude:** مدل Claude Opus 5.5 ($4/$20)، همان مدلی که Anthropic به مشتریان توصیه می‌کند با آن شروع کنند. امتیاز ۵۹ می‌گیرد و در Terminal-Bench 4.1 با Fable 5.2 برابر است (۶۵.۷۶٪، Claude Code، بیشینه‌ی effort) با کمتر از یک‌سوم هزینه‌ی اجرا. مدل Sonnet 5.5 ($2/$10) در حالت `max` تقریباً همان هزینه به ازای هر وظیفه را دارد، پس آن را فقط در effort پایین‌تری که ارزیابی‌هایتان می‌پذیرند به کار ببرید.
- **پشته‌ی Google:** مدل Gemini 4 Hydrogen ($1.50/$7.50) برای کارهای روزمره و Neon ($3/$15) برای کارهای تعاملی دشوار. مدل Neon (۶۲) با هزینه‌ی کمتر به ازای هر وظیفه از Carbon گران‌تر (۶۰، $4/$20) پیشی می‌گیرد. مدل‌های Gemini 4 طبق برنامه از ۱۲ ژانویه ۲۰۲۷ نوشتن در کش را به‌صورت پیش‌فرض با ضریب ۱.۲۵ برابر صورت‌حساب می‌کنند؛ برای Promptهای یک‌بارمصرف کش را خاموش کنید.
- **سقف توانایی:** مدل GPT-6.3 Astra ($8/$40، ۱۱ دسامبر) با هزینه‌ی $6.13 به ازای هر وظیفه امتیاز ۶۴ می‌گیرد؛ effort آن را به‌صورت صریح تنظیم کنید. مدل Claude Fable 5.2 ($8/$40) بالاترین امتیاز، یعنی ۶۵، را دارد اما با هزینه‌ی $26.54 و ۴۲ دقیقه به ازای هر وظیفه؛ پس فقط وقتی ارزیابی‌های شما نشان می‌دهد Opus 5.5 در `xhigh` یا `max` کم می‌آورد بابت آن هزینه کنید.
- **حجم بالا:** مدل‌های GPT-6 Luna و Claude Haiku 5.5، هر دو $0.10/$0.50؛ اما Haiku 5.5 وقتی Prompt از ۱۰۰ هزار Token بگذرد کل درخواست را با $0.50/$2.50 محاسبه می‌کند. مدل Muse Ember 1.1 ($0.07/$0.35، امتیاز ۴۱ با هزینه‌ی $0.077 به ازای هر وظیفه) را آزمایش کنید، اما چون جدید است محدودیت‌های نرخ و شرایط داده‌ی آن را بررسی نمایید. مدل Gemini 3.8 Flash از ۱ ژانویه ۲۰۲۷ دو برابر شده و به $1.50/$7.50 می‌رسد که هم‌قیمت Hydrogen است، در حالی که Hydrogen ۲۳ امتیاز بالاتر می‌گیرد.
- **فراخوانی‌های نوع‌دار بله/خیر، انتخاب و امتیاز:** به‌جای مدل چت از یک مدل تصمیم‌گیری استفاده کنید. سرویس Decisions API شرکت OpenAI و Gemini Decision 2 (پیش‌نمایش روی Google Cloud) هر دو $0.10 به ازای هر ۱ میلیون ورودی و هیچ هزینه‌ای برای خروجی می‌گیرند؛ آستانه‌ها را روی برچسب‌های خودتان تنظیم کنید. [مدل‌های تصمیم‌گیری و Decision APIها](02-model-landscape/05-decision-models-and-decision-apis.md) را ببینید.
- **وزن‌های باز:** مدل Kimi K3.1 Pro با امتیاز ۴۷ پیشتاز است، یعنی ۱۸ امتیاز کمتر از بهترین مدل بسته. مدل DeepSeek V4.1-Flash-1214 (۴۱، مجوز MIT) پیش‌فرض زمانی است که هیچ قید مجوزی نمی‌خواهید، Amazon Ergo (۳۸) برترین گزینه‌ی با منشأ آمریکا است و Qwen4-35B-A3B (۲۵، Apache 2.0) روی یک GPU جا می‌شود. ابتدا مجوز را بخوانید: مدل‌های Kimi K3.1 Pro و Ergo برای کسب‌وکارهای مدل‌به‌عنوان‌سرویس (MaaS) با درآمد بالای ۲۰ میلیون دلار آمریکا به قرارداد جداگانه نیاز دارند و Mistral Large 4 برای هر کسب‌وکاری از این دست نیاز به قرارداد دارد.
- **پیش از جابه‌جایی:** شرکت OpenAI بالای ۲۷۲ هزار Token ورودی کل درخواست را با نرخ Context طولانی محاسبه می‌کند. در GPT-6.2 و بالاتر، ویرایش کانتکست قبلی باعث حذف آیتم‌های استدلال مدل می‌شود و `instructions` سطح بالا بدون کش صورت‌حساب می‌شوند؛ پس به‌جای ویرایش، فقط اضافه (append) کنید و قواعد ثابت را در نخستین پیام `developer` قرار دهید. مدل Fable 5.2 هنگام بازنویسی تاریخچه خطای ۴۰۰ برمی‌گرداند و هیچ مدلی جز Mythos 5.2 نمی‌تواند بلوک‌های تفکر آن را بخواند. مدل‌های Opus 5.5، Sonnet 5.5 و Fable 5.2 مقدار اجباری `tool_choice` را رد می‌کنند.

تفکیک کامل در [طبقه‌بندی مدل‌ها](02-model-landscape/01-model-taxonomy.md) و [راهنمای انتخاب مدل](02-model-landscape/04-model-selection-guide.md) آمده است.

---

## 🎯 این راهنما چیست (و چه چیزی نیست)

**این راهنما:**
- یک مرجع سطح Staff برای طراحی سیستم‌های هوش مصنوعی در محیط تولید است (RAG، Agentها، MCP، pipelineهای ارزیابی، ایزوله‌سازی چندمستأجره (multi-tenant)).
- همراه مصاحبه است با ۲۰۳ سؤال واقعی (شامل مجموعه‌ی هوش مصنوعی صوتی و مجموعه‌ای برگرفته از گزارش‌های اخیر مصاحبه‌ی داوطلبان)، چارچوب‌های پاسخ‌دهی همراه با یک رونوشت آزمایشی نمونه، و ده تمرین تخته‌سفید، به‌روز تا دسامبر ۲۰۲۶.
- یک سند زنده است که انتشار مدل‌های جدید، تغییرات پروتکل‌ها و الگوهای نوظهور را هم‌زمان با عرضه دنبال می‌کند.
- در مورد مصالحه‌ها (tradeoffها) نظر دارد: تاخیر (Latency) در برابر هزینه، دقت در برابر وفاداری به منبع، Agent تکی در برابر چند-Agent.
- رایگان، با مجوز MIT است و PRهای فعالان این حوزه را می‌پذیرد.

**این راهنما نیست:**
- آموزش Python، PyTorch یا مبانی یادگیری ماشین (با یک دوره شروع کنید؛ [COURSES.md](COURSES.md) را ببینید).
- یک راهنمای بی‌طرف نسبت به فروشندگان؛ مدل‌ها، قیمت‌ها و فریم‌ورک‌های مشخص را نام می‌برد، چون سیستم‌های واقعی به انتخاب‌های واقعی نیاز دارند.
- جایگزینی برای ساختن عملی؛ آن را کنار یک پروژه بخوانید، نه به‌جای آن.
- خلاصه‌ی مقالات پژوهشی؛ مقاله‌ها را وقتی ارجاع می‌دهد که عملکرد را تغییر دهند، نه برای کامل بودن.

---

## 📖 ساختار راهنما

```
├── 00-interview-prep/           # Questions (203), frameworks, exercises, job-market trends (December 2026)
├── 01-foundations/              # Transformers, attention, embeddings
├── 02-model-landscape/          # Claude Opus 5.5 and Fable 5.2, GPT-6.2 and 6.3, Gemini 4, Grok 4.7, open weights, pricing, decision models
├── 03-training-and-adaptation/  # Fine-tuning, LoRA, DPO, distillation, RLVR/GRPO
├── 04-inference-optimization/   # KV cache, PagedAttention, vLLM, diffusion LLMs, on-device
├── 05-prompting-and-context/    # Prompt engineering, CoT, Extended Thinking, DSPy, prompt injection
├── 06-retrieval-systems/        # RAG, chunking, GraphRAG, Agentic RAG, ColBERT, Contextual Retrieval, data engineering
├── 07-agentic-systems/          # MCP (spec 2026-07-28), A2A v1.0.1, multi-agent, computer-use, durable execution, loop engineering, long-running and async agents
├── 08-memory-and-state/         # L1-L3 memory tiers, Mem0, caching
├── 09-frameworks-and-tools/     # LangGraph, DSPy, LlamaIndex, Claude Code, OpenCoder, framework churn
├── 10-document-processing/      # Vision-LLM OCR, multimodal parsing
├── 11-infrastructure-and-mlops/ # GPU clusters, LLMOps, AI gateways, FinOps and cost
├── 12-security-and-access/      # LLM security, RBAC, ABAC, multi-tenant isolation, patching and secure defaults
├── 13-reliability-and-safety/   # Guardrails, red-teaming, AI governance and compliance
├── 14-evaluation-and-observability/ # RAGAS, LangSmith, benchmarks & leaderboards, drift detection
├── 15-ai-design-patterns/       # Pattern catalog, anti-patterns
├── 16-case-studies/             # Real-world architectures with diagrams
├── 17-tool-use-and-computer-agents/ # OpenClaw, Computer Use, tool agents, safety
├── 18-voice-and-audio-agents/   # Voice agents: pipeline, speech-to-speech, duplex front ends, turn-taking, cost per minute
├── 19-multimodal-generation/    # Image/video/audio generation: pipelines, provenance, evaluation
├── GLOSSARY.md                  # Every term defined
│
├── ai_evals_comprehensive_study_guide.md      # 🔬 Deep-dive: AI Evals (Phoenix + Langfuse)
├── ai_evals_complete_guide_langwatch_langfuse.md  # 🔬 Deep-dive: AI Evals (LangWatch + Langfuse)
├── COURSES.md                   # 🎓 Recommended courses & learning paths
├── TRANSITION_GUIDE.md          # 🔄 Transition from Backend/QA/PM/EM to AI roles
└── RESEARCH-RADAR.md            # 🛰️ Frontier research radar: trending papers and what to learn next
```

### فصل‌ها بر اساس مرحله‌ی چرخه‌ی عمر سیستم هوش مصنوعی

```mermaid
mindmap
  root((AI System Design Guide))
    Foundations
      LLM Internals
      Model Landscape
      Training and Adaptation
    Build
      Prompting and Context
      Retrieval Systems
      Agentic Systems
      Tool Use and Computer Agents
      Voice and Audio Agents
      Multimodal Generation
    Operate
      Inference Optimization
      Memory and State
      Frameworks and Tools
      Infrastructure and MLOps
    Govern
      Security and Access
      Reliability and Safety
      Evaluation and Observability
    Apply
      Design Patterns
      Case Studies
      Interview Prep
```

---

## 🔥 مطالعه‌ی موردی‌های برجسته

مسائل واقعی مصاحبه با راه‌حل کامل و نمودار:

| مطالعه‌ی موردی | مسئله | الگوهای کلیدی |
|------------|---------|--------------|
| [جست‌وجوی بلادرنگ](16-case-studies/06-real-time-search.md) | تازگی داده در ۵ دقیقه در مقیاس بالا | قابلیت Streaming + جست‌وجوی ترکیبی |
| [Agent کدنویسی](16-case-studies/07-autonomous-coding-agent.md) | تغییرات خودکار چندفایلی | محیط Sandboxing + اصلاح خودکار |
| [SaaS چندمستأجره (multi-tenant)](16-case-studies/08-multi-tenant-saas.md) | سناریوی Coca-Cola و Pepsi روی یک زیرساخت | ایزوله‌سازی دفاع در عمق |
| [پشتیبانی مشتری](16-case-studies/09-customer-support-automation.md) | نرخ حل خودکار ۶۰٪ | مسیریابی لایه‌ای + ارجاع (Escalation) |
| [هوش اسناد](16-case-studies/10-document-intelligence.md) | استخراج از ۵۰ هزار قرارداد در ماه | مدل Vision-LLM + استخراج‌گرهای موازی |
| [موتور توصیه‌گر](16-case-studies/11-recommendation-engine.md) | توضیحات شخصی‌سازی‌شده برای ۵۰ میلیون کاربر | رتبه‌بندی ML + توضیحات LLM |
| [اتوماسیون انطباق](16-case-studies/12-compliance-automation.md) | پیش‌غربال‌گری مقررات FDA | استخراج ادعا + پایگاه داده‌ی رویه‌های قبلی |
| [هوش مصنوعی صوتی در سلامت](16-case-studies/13-voice-ai-healthcare.md) | تولید بلادرنگ یادداشت بالینی | سامانه ASR تحت BAA + یادداشت‌های مبتنی بر منبع + بازبینی پرستار |
| [تشخیص تقلب](16-case-studies/14-fraud-detection.md) | تصمیم در ۱۰۰ms با توضیح‌پذیری | ترکیب ML + قواعد |
| [مدیریت دانش](16-case-studies/15-knowledge-management.md) | ۲ میلیون سند با کنترل دسترسی | معماری RAG آگاه از دسترسی |
| [Agent کنترل کامپیوتر](16-case-studies/16-computer-use-agent-production.md) | خودکارسازی گزارش هزینه در ۳ رابط قدیمی | فناوری Firecracker VMs + Action Gate + دفاع در برابر IPI |
| [Fine-tuning چندمستأجره (multi-tenant)](16-case-studies/17-multi-tenant-fine-tuning-platform.md) | ۲۸۰ مستأجر روی یک مدل پایه‌ی مشترک + LoRA مخصوص هر مستأجر | روش LoRA Hot-Swap + Eval-as-PRD برای هر مستأجر |
| [CI/CD مبتنی بر ارزیابی](16-case-studies/18-eval-gated-cicd.md) | مسدود کردن PRهایی که کیفیت هوش مصنوعی را پس‌رفت می‌دهند | مجموعه‌های طلایی + داورهای LLM + اصلاح آماری |
| [تقطیر برای مشتری](16-case-studies/19-customer-distillation-pipeline.md) | کاهش صورت‌حساب ۵۰ هزار دلاری ماهانه‌ی مدل پیشرو به حدود ۹ هزار دلار در ماه با بازگشت سرمایه‌ی کمتر از ۳ ماه | تقطیر مبتنی بر Trace + عرضه‌ی Canary |
| [Agent دانش MCP](16-case-studies/20-mcp-knowledge-agent.md) | پاسخ‌های میان‌سیستمی از Snowflake/Confluence/Jira/Slack | پروتکل MCP + OAuth Resource Server + دروازه‌بندی قابلیت‌ها |

---

## 🔬 راهنماهای عمیق جانبی

دو راهنمای همراه (هر کدام بیش از ۳٬۰۰۰ خط) ارزیابی هوش مصنوعی را از ابتدا تا انتها برای مهندسان، PMها و QAها پوشش می‌دهند:

| راهنما | پلتفرم‌های پوشش‌داده‌شده | محتوا |
|-------|------------------|---------------|
| [ارزیابی هوش مصنوعی: راهنمای مطالعه‌ی جامع](ai_evals_comprehensive_study_guide.md) | Arize Phoenix + Langfuse | مدل LLM-as-a-Judge، ارزیابی RAG، ارزیابی چندنوبتی، ایمنی محیط تولید، اصلاح آماری با `judgy`، مسیر یادگیری ۳۰ روزه |
| [ارزیابی هوش مصنوعی: راهنمای LangWatch + Langfuse](ai_evals_complete_guide_langwatch_langfuse.md) | LangWatch + Langfuse | همان سرفصل‌ها با بیش از ۳۰ ارزیاب آماده‌ی LangWatch، مقایسه‌ی پلتفرم‌ها کنار هم، راهنمای انتخاب پلتفرم |

**موضوعات پوشش‌داده‌شده در هر دو راهنما:**
- راه‌اندازی tracing و observability (Phoenix، LangWatch، Langfuse)
- تحلیل خطا: کدگذاری باز ← کدگذاری محوری ← طبقه‌بندی حالت‌های شکست
- ساخت داورهای LLM با تقسیم Train/Dev/Test و کالیبراسیون با ground truth
- ارزیابی‌های مبتنی بر کد (regex، JSON schema، اعتبارسنج‌های قالب)
- ارزیابی‌های ویژه‌ی RAG: faithfulness، context recall، answer relevance
- ارزیابی pipelineهای چندمرحله‌ای و ارزیابی مکالمه‌ی چندنوبتی
- سپرهای امنیتی (Guardrailهای) محیط تولید، پایش ایمنی، تشخیص drift بلادرنگ
- اصلاح آماری با کتابخانه‌ی `judgy`
- بهترین شیوه‌های حاشیه‌نویسی انسانی و توافق بین ارزیاب‌ها
- بهینه‌سازی هزینه و تاخیر (Latency) برای pipelineهای ارزیابی در مقیاس بالا

---

## 🎓 برای آمادگی مصاحبه

مصاحبه‌های مهندسی هوش مصنوعی و طراحی سیستم چنین سؤال‌هایی می‌پرسند:

> «یک سیستم RAG چندمستأجره (multi-tenant) طراحی کنید که رقبا نتوانند داده‌های یکدیگر را ببینند.»

> «Agent شما برای یک کار ۳ مرحله‌ای ۱۵ مرحله برمی‌دارد. چطور اشکال‌زدایی می‌کنید؟»

این راهنما **الگوهای مشخص**، **مصالحه‌های واقعی** و **حالت‌های شکست در محیط تولید** را در اختیارتان می‌گذارد: عمقی که مصاحبه‌کنندگان در سطوح ارشد انتظار دارند.

➡️ از [آمادگی مصاحبه](00-interview-prep/) شروع کنید

**پیش از مصاحبه‌ی اصلی یک تمرین عملی می‌خواهید؟** خواندن پاسخ‌های قوی دانش می‌سازد، اما مصاحبه چیز دیگری را می‌سنجد: توضیح یک طراحی با صدای بلند، زیر فشار زمان، در حالی که کسی روی مصالحه‌هایتان فشار می‌آورد. پاسخ‌هایتان را با یک دوست یا همکار تمرین کنید، از او بخواهید حرفتان را قطع کند و مصالحه‌ها را زیر سؤال ببرد، و [تمرین‌های تخته‌سفید](00-interview-prep/04-whiteboard-exercises.md) را زمان‌دار حل کنید.

---

## ❓ پرسش‌های متداول

### طراحی سیستم هوش مصنوعی چیست؟
طراحی سیستم هوش مصنوعی شاخه‌ای است که به معماری سیستم‌های مناسب محیط تولید می‌پردازد که حول LLMها، بازیابی، Agentها و ارزیابی ساخته می‌شوند. این شاخه انتخاب مدل، pipelineهای RAG، ارکستراسیون Agent، حافظه، observability و ایمنی را پوشش می‌دهد. برای آشنایی اولیه، [سازوکار داخلی LLM](01-foundations/01-llm-internals.md) و [الگوهای طراحی هوش مصنوعی](15-ai-design-patterns/) را ببینید.

### چگونه برای مصاحبه‌ی مهندسی هوش مصنوعی آماده شوم؟
از [بانک سؤالات](00-interview-prep/01-question-bank.md) (۲۰۳ سؤال تا دسامبر ۲۰۲۶) شروع کنید، سپس با [چارچوب‌های پاسخ‌دهی](00-interview-prep/02-answer-frameworks.md) و [تمرین‌های تخته‌سفید](00-interview-prep/04-whiteboard-exercises.md) تمرین کنید. بیشتر مصاحبه‌های ارشد، طراحی RAG، اشکال‌زدایی Agent، ایزوله‌سازی چندمستأجره (multi-tenant) و مصالحه‌های هزینه/تاخیر (Latency) را می‌سنجند که همگی در [مطالعه‌ی موردی‌ها](16-case-studies/) پوشش داده شده‌اند. پیش از مصاحبه‌ی واقعی، دست‌کم یک مصاحبه‌ی آزمایشی زمان‌دار با کسی انجام دهید که حرفتان را قطع کند و زیر سؤال ببرد.

### معماری RAG (Retrieval-Augmented Generation) چیست؟
معماری RAG الگویی است که در آن یک LLM پیش از تولید پاسخ، زمینه‌ی مرتبط را از یک منبع دانش خارجی (پایگاه داده‌ی برداری (Vector Database)، شاخص جست‌وجو، گراف) بازیابی می‌کند؛ این کار توهم را کاهش می‌دهد و پاسخ‌ها را به داده‌های شما متکی می‌سازد. pipeline کامل در [مبانی RAG](06-retrieval-systems/01-rag-fundamentals.md) و مقیاس‌پذیر کردن آن در [RAG در محیط تولید](06-retrieval-systems/14-production-rag-at-scale.md) آمده است.

### ایجنت‌های (Agentهای) هوش مصنوعی چیستند و چه تفاوتی با چت‌بات‌ها دارند؟
ایجنت‌های (Agentهای) هوش مصنوعی سیستم‌های مبتنی بر LLM هستند که برای رسیدن به اهداف، طی چند مرحله برنامه‌ریزی می‌کنند، ابزار فرا می‌خوانند و عمل می‌کنند؛ در حالی که چت‌بات‌ها معمولاً در یک نوبت پاسخ می‌دهند. Agentها حلقه، حافظه، بازیابی از خطا و استفاده از ابزار از طریق پروتکل‌هایی مانند MCP را وارد کار می‌کنند. از [مبانی Agent](07-agentic-systems/01-agent-fundamentals.md) شروع کنید.

### پروتکل MCP (Model Context Protocol) چیست و چه تفاوتی با A2A دارد؟
پروتکل MCP یک پروتکل باز است که به برنامه‌های LLM امکان می‌دهد ابزارها و منابع داده‌ی خارجی را به شیوه‌ای استاندارد کشف و فراخوانی کنند. A2A (Agent2Agent) پروتکل مکمل برای سپردن کار به Agentی است که کنترلش را ندارید: Agent راه دور یک Agent Card را در `/.well-known/agent-card.json` منتشر می‌کند، کلاینت برایش پیام می‌فرستد و Agent راه دور تصمیم می‌گیرد یک task طولانی‌مدت باز کند یا نه. این دو لایه‌های متفاوتی را حل می‌کنند: MCP مرز ابزار است و A2A مرز Agent، و بیشتر سیستم‌ها مدت‌ها پیش از نیاز به A2A به MCP نیاز دارند. هر دو اکنون زیر نظر Agentic AI Foundation متعلق به Linux Foundation هستند (A2A در اوت ۲۰۲۶ پیوست). نسخه‌ها را در مصاحبه دقیق ذکر کنید: spec پروتکل MCP به‌صورت بازنگری‌های تاریخ‌دار منتشر می‌شود، نسخه‌ی فعلی (2026-07-28) هسته‌ی پروتکل را stateless کرد، نسخه‌ی بعدی برای ۳۰ مارس ۲۰۲۷ برنامه‌ریزی شده است و چیزی به نام «MCP 2.0» وجود ندارد؛ آخرین انتشار spec برای A2A نسخه‌ی v1.0.1 است. [استفاده از ابزار و MCP](07-agentic-systems/03-tool-use-and-mcp.md) را ببینید.

### در محیط تولید از کدام LLM استفاده کنم: Claude، GPT، Gemini یا متن‌باز؟
بستگی به بودجه‌ی تاخیر (Latency)، طول زمینه (Context length)، هزینه به ازای هر کار (تعداد Token در هر کار ضربدر قیمت، نه قیمت به ازای هر Token)، کیفیت استفاده از ابزار و محل نگهداری داده دارد. یک نقطه‌ی شروع معقول برای دسامبر ۲۰۲۶: مدل GPT-6.2 Sol ($2/$10 به ازای هر ۱ میلیون) برای ایجنت‌های عمومی و بیشتر ترافیک محیط تولید، Claude Opus 5.5 ($4/$20) برای ایجنت‌های کدنویسی روی پشته‌ی Claude، مدل Gemini 4 Hydrogen ($1.50/$7.50) در Google، مدل‌های GPT-6 Luna یا Claude Haiku 5.5 ($0.10/$0.50، مدل Haiku فقط روی Promptهای زیر ۱۰۰ هزار Token) برای حجم بالا، و GPT-6.3 Astra یا Claude Fable 5.2 ($8/$40) فقط وقتی ارزیابی‌های شما نشان می‌دهد رده‌های ارزان‌تر کم می‌آورند. برای فراخوانی‌های نوع‌دار بله/خیر، انتخاب یا امتیاز، از یک [مدل تصمیم‌گیری](02-model-landscape/05-decision-models-and-decision-apis.md) استفاده کنید. فصل‌های [طبقه‌بندی مدل‌ها](02-model-landscape/01-model-taxonomy.md) و [قیمت‌گذاری](02-model-landscape/03-pricing-and-costs.md) این‌ها را با Grok 4.7، خانواده‌ی Muse از Meta و مدل‌های با وزن باز مانند Kimi K3.1 Pro، DeepSeek V4.1-Flash و Amazon Ergo مقایسه می‌کنند و [راهنمای انتخاب مدل](02-model-landscape/04-model-selection-guide.md) آن‌ها را به یک درخت تصمیم تبدیل می‌کند. پیش از جابه‌جایی، ارزیابی‌های خودتان را اجرا کنید: امتیازهای فروشندگان بین harnessها و تنظیمات effort قابل انتقال نیستند.

### چگونه یک LLM یا سیستم RAG را در محیط تولید ارزیابی کنم؟
ارزیابی‌های آفلاین (LLM-as-a-judge با کالیبراسیون ground-truth)، معیارهای آنلاین (faithfulness، context recall، answer relevance) و tracing پیوسته را ترکیب کنید. راهنماهای عمیق همراه، یعنی [ارزیابی هوش مصنوعی: Phoenix + Langfuse](ai_evals_comprehensive_study_guide.md) و [ارزیابی هوش مصنوعی: LangWatch + Langfuse](ai_evals_complete_guide_langwatch_langfuse.md)، این فرایند را از ابتدا تا انتها شرح می‌دهند.

### چگونه یک سیستم RAG چندمستأجره (multi-tenant) ایمن بسازم؟
از دفاع در عمق استفاده کنید: شاخص‌ها یا namespaceهای جداگانه برای هر مستأجر، بررسی دسترسی در زمان کوئری و guardهای لایه‌ی Prompt. فصل [کنترل دسترسی](12-security-and-access/02-access-control.md) و [مطالعه‌ی موردی SaaS چندمستأجره (multi-tenant)](16-case-studies/08-multi-tenant-saas.md) الگوهایی را پوشش می‌دهند که هم در مصاحبه و هم در محیط تولید پابرجا می‌مانند.

### معماری RAG عاملی (Agentic RAG) چیست؟
معماری RAG عاملی، بازیابی را با یک حلقه‌ی Agent ترکیب می‌کند که می‌تواند تصمیم بگیرد چه چیزی را جست‌وجو کند، چه زمانی دوباره کوئری بزند و چه زمانی ارجاع دهد، به‌جای اجرای یک گذر ثابت بازیابی-سپس-تولید. برای معماری‌ها و مصالحه‌ها [RAG عاملی](06-retrieval-systems/08-agentic-rag.md) را ببینید.

### آیا این راهنما رایگان است؟ می‌توانم مشارکت کنم؟
بله، با مجوز MIT و رایگان است. PRها پذیرفته می‌شوند؛ [راهنمای مشارکت](CONTRIBUTING.md) را ببینید. اگر حالت‌های شکست محیط تولید، بنچمارک‌های مدل جدید یا سؤالات مصاحبه برای افزودن دارید، یک PR باز کنید.

### این راهنما هر چند وقت به‌روز می‌شود؟
به‌طور مداوم. انتشار مدل‌های جدید، تغییرات پروتکل‌ها (MCP، A2A) و الگوهای نوظهور هم‌زمان با عرضه اضافه می‌شوند. به‌روزرسانی دسامبر ۲۰۲۶، مدل‌ها، قیمت‌ها، پروتکل‌ها، کف‌های امنیتی و نسخه‌های فریم‌ورک را به وضعیت ۱۶ دسامبر ۲۰۲۶ رساند و سه فصل جدید اضافه کرد: [مدل‌های تصمیم‌گیری و Decision APIها](02-model-landscape/05-decision-models-and-decision-apis.md)، [ایجنت‌های طولانی‌مدت و ناهمگام](07-agentic-systems/13-long-running-and-async-agents.md) و [وصله‌زنی پشته‌ی هوش مصنوعی و پیش‌فرض‌های امن](12-security-and-access/03-patching-and-secure-defaults.md). بانک سؤالات با ده [سؤال دسامبر ۲۰۲۶](00-interview-prep/01-question-bank.md#advanced-questions---december-2026) (Q194-Q203)، در کنار سی [سؤال از گزارش‌های اخیر مصاحبه](00-interview-prep/01-question-bank.md#questions-from-recent-interview-reports) (Q156-Q185) و هشت [سؤال نوامبر ۲۰۲۶](00-interview-prep/01-question-bank.md#advanced-questions---november-2026) (Q186-Q193)، به ۲۰۳ سؤال رسید. فصل‌های [روندهای بازار کار](00-interview-prep/06-job-market-trends-2026.md)، [ایجنت‌های صوتی](18-voice-and-audio-agents/01-realtime-voice-agents.md) و [رادار پژوهش](RESEARCH-RADAR.md) نیز بازنگری شدند.

### اگر از بک‌اند، QA، PM یا EM به هوش مصنوعی گذار می‌کنم، می‌توانم از این راهنما استفاده کنم؟
بله. [راهنمای گذار نقش](TRANSITION_GUIDE.md) مهارت‌های فعلی را به مسیرهای مهندس هوش مصنوعی، MLE و معمار هوش مصنوعی نگاشت می‌کند، با مسیرهای مطالعه برای هر نقش. آن را با [COURSES.md](COURSES.md) برای منابع یادگیری منتخب همراه کنید.

---

## 🔄 کتاب زنده

این راهنما موارد زیر را دنبال می‌کند:
- انتشار مدل‌های جدید و عملکرد واقعی آن‌ها
- الگوهای نوظهور (MCP، Agentic RAG، Flow Engineering)
- قیمت‌ها و محدودیت‌های نرخ به‌روز
- منسوخ‌شدن‌ها و تغییر بهترین شیوه‌ها

**⭐ ستاره بدهید و Watch کنید** تا هنگام ارسال به‌روزرسانی‌ها مطلع شوید.

---

## 🤝 مشارکت

اطلاعات منسوخ پیدا کردید؟ تجربه‌ی محیط تولید برای به‌اشتراک‌گذاری دارید؟ PRها خوش‌آمدند.
[راهنمای مشارکت](CONTRIBUTING.md) را ببینید.

---

## 👋 در ارتباط بمانید

اگر این نسخه‌ی فارسی برایتان مفید است، ساده‌ترین راه حمایت این است که به مخزن ستاره بدهید و آن را Watch کنید تا از به‌روزرسانی‌ها باخبر شوید:

- **سایت نسخه‌ی فارسی:** [saeidmhd.github.io/ai-system-design-guide](https://saeidmhd.github.io/ai-system-design-guide/) - مطالعه‌ی آنلاین با جست‌وجو و فونت فارسی.
- **گیت‌هاب (GitHub):** [@saeidmhd](https://github.com/saeidmhd) - نسخه‌ی فارسی و به‌روزرسانی‌های ترجمه.
- **مخزن اصلی (انگلیسی):** [ombharatiya/ai-system-design-guide](https://github.com/ombharatiya/ai-system-design-guide) - منبع اصلی محتوا.
- **وب‌سایت نسخه‌ی اصلی:** [aidaddy.tech](https://www.aidaddy.tech) - خواندن نسخه‌ی انگلیسی با جست‌وجو و ناوبری تمیز.
- **گزارش اشکال ترجمه:** از طریق [Issues](https://github.com/saeidmhd/ai-system-design-guide/issues).

<p align="center">
  <a href="https://github.com/saeidmhd"><img src="https://img.shields.io/badge/Follow%20on%20GitHub-saeidmhd-181717?style=for-the-badge&logo=github" alt="Follow on GitHub"></a>
</p>

---

## 📄 مجوز

مجوز MIT. [LICENSE](LICENSE) را ببینید. اعلان حق نشر و مجوز نویسنده‌ی اصلی در این مخزن حفظ شده است.

---

<p align="center">
  <b>نسخه‌ی فارسی: <a href="https://github.com/saeidmhd">@saeidmhd</a> · نویسنده‌ی اصلی: <a href="https://github.com/ombharatiya">Om Bharatiya</a></b>
</p>