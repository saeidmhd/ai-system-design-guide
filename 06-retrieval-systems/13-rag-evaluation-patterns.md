<div dir="rtl">

# الگوهای ارزیابی RAG

ارزیابی، دشوارترین مسئله حل‌نشده در RAG است. شما می‌توانید یک پایپ‌لاین بازیابی را در عرض یک روز بسازید؛ اما دانستن اینکه آیا واقعاً کار می‌کند یا خیر، هفته‌ها زمان می‌برد. صنعت روی یک استراتژی ارزیابی لایه‌بندی‌شده به توافق رسیده است: سه‌گانه RAG برای صحت عملکرد، معیارهای سطح مؤلفه برای اشکال‌زدایی، و آزمون رگرسیون خودکار برای ایمنی محیط عملیاتی. ابزارهای Langfuse، LangWatch، Braintrust و Arize Phoenix همگی دستورالعمل‌های ارزیابی بومی RAG را ارائه می‌دهند؛ انتخاب از میان آن‌ها بر اساس مدل استقرار (Deployment) (میزبانی شخصی در برابر SaaS) و نیاز شما به مسدودسازی CI/CD مبتنی بر ارزیابی انجام می‌شود.

## فهرست مطالب

- [سه‌گانه RAG](#the-rag-triad)
- [فریم‌ورک و معیارهای RAGAS](#ragas-framework-and-metrics)
- [ارزیابی در سطح مؤلفه](#component-level-evaluation)
- [استفاده از LLM به‌عنوان داور (LLM-as-Judge) برای RAG](#llm-as-judge-for-rag)
- [ساخت مجموعه‌های آزمون مرجع (Golden Test Sets)](#building-golden-test-sets)
- [آزمون رگرسیون خودکار](#automated-regression-testing)
- [مانیتورینگ محیط عملیاتی](#production-monitoring)
- [هزینه ارزیابی در مقیاس بالا](#cost-of-evaluation-at-scale)
- [مقایسه ابزارها](#tools-comparison)
- [زاویه دید مصاحبه طراحی سیستم](#system-design-interview-angle)
- [منابع](#references)

---

<a id="the-rag-triad"></a>

## سه‌گانه RAG

سه‌گانه RAG فریم‌ورک بنیادین برای ارزیابی سیستم‌های RAG است. این فریم‌ورک صحت عملکرد را به سه بُعد مستقل تجزیه می‌کند که هر یک حالت شکست متفاوتی را شناسایی می‌کنند.

<div dir="ltr">

```
                          User Query
                              |
                              v
                    +-------------------+
                    |    RETRIEVER      |
                    +-------------------+
                              |
                   (1) Context Relevance
                    "Did we retrieve the
                     right documents?"
                              |
                              v
                    +-------------------+
                    |    GENERATOR      |
                    +-------------------+
                         /         \
            (2) Groundedness      (3) Answer Relevance
            "Is the answer         "Does the answer
             supported by           address the actual
             the context?"          question?"
                  |                       |
                  v                       v
             No hallucination       No tangential answers
```

</div>

### بُعد ۱: ارتباط بافتار (Context Relevance)

**پرسش**: آیا هر Chunk بازیابی‌شده واقعاً با پرسش کاربر مرتبط است؟

**چه چیزی را شناسایی می‌کند**: بازیابی نامناسب. جستجوی برداری اسنادی درباره موضوعی اشتباه بازگردانده است، یا پرسش مبهم بوده و بازیاب (Retriever) حدس اشتباهی زده است.

**نحوه اندازه‌گیری**:
- برای هر Chunk بازیابی‌شده، این پرسش مطرح می‌شود: «آیا این Chunk با پاسخ‌دادن به پرسش مرتبط است؟»
- امتیاز: (تعداد Chunkهای مرتبط) / (تعداد کل Chunkهای بازیابی‌شده)
- امتیاز 0.3 به این معناست که ۷۰٪ از بافتار بازیابی‌شده نویز است و LLM را مجبور می‌کند تا در توده‌ای نامرتبط دنبال سوزن بگردد.

**چرا اهمیت دارد**: ارتباط پایین بافتار ریشه اصلی اغلب شکست‌های RAG است. حتی یک مولد بی‌نقص نیز نمی‌تواند از بافتاری نامرتبط، پاسخی مناسب تولید کند.

### بُعد ۲: استنادپذیری / وفاداری (Groundedness / Faithfulness)

**پرسش**: آیا تک‌تک ادعاهای مطرح‌شده در پاسخ تولیدی توسط بافتار بازیابی‌شده پشتیبانی می‌شوند؟

**چه چیزی را شناسایی می‌کند**: توهم (Hallucination). مدل LLM ادعاهایی را تولید کرده است که معقول به نظر می‌رسند اما در اسناد بازیابی‌شده وجود ندارند.

**نحوه اندازه‌گیری**:
- پاسخ به ادعاها/گزاره‌های مجزا تجزیه می‌شود.
- برای هر ادعا، بافتار بازیابی‌شده به دنبال شواهد پشتیبان جستجو می‌شود.
- امتیاز: (تعداد ادعاهای پشتیبانی‌شده) / (تعداد کل ادعاها)
- امتیاز 0.7 به این معناست که ۳۰٪ از پاسخ دچار توهم است.

**چرا اهمیت دارد**: این معیاری است که مشتریان سازمانی بیش از هر چیز به آن اهمیت می‌دهند. یک سیستم RAG غیروفادار بدتر از نداشتن RAG است، زیرا پاسخ‌های غلط اما مطمئن‌نما به همراه ارجاعات ساختگی تولید می‌کند.

### بُعد ۳: ارتباط پاسخ (Answer Relevance)

**پرسش**: آیا پاسخ نهایی واقعاً به آنچه کاربر پرسیده است پاسخ می‌دهد؟

**چه چیزی را شناسایی می‌کند**: پاسخ‌های حاشیه‌ای و نامربوط. بازیابی مناسب بوده، پاسخ مستند است، اما به پرسش پاسخ نمی‌دهد. این حالت زمانی رایج است که بازیاب محتوایی مرتبط اما غیرمنطبق با هدف پرسش پیدا می‌کند.

**نحوه اندازه‌گیری**:
- تولید N پرسش فرضی که پاسخ تولیدشده می‌توانست جوابی مناسب برای آن‌ها باشد.
- اندازه‌گیری شباهت معنایی بین این پرسش‌های فرضی و پرسش اولیه.
- شباهت بالا نشان‌دهنده مرتبط بودن پاسخ با موضوع است.

**چرا اهمیت دارد**: یک سیستم ممکن است بافتار مرتبط را بازیابی کند و آن را به‌طور وفادارانه خلاصه نماید، اما همچنان نکته اصلی پرسش را نادیده بگیرد. معیار ارتباط پاسخ این مشکل را شناسایی می‌کند.

### حالت‌های شکست سه‌گانه

| الگوی شکست | ارتباط بافتار | استنادپذیری (Groundedness) | ارتباط پاسخ | علت ریشه‌ای |
|----------------|-------------------|-------------|-----------------|------------|
| معماری RAG مناسب | بالا | بالا | بالا | سیستم به‌درستی کار می‌کند |
| بازیابی نامناسب | **پایین** | بالا | پایین | پیکربندی نادرست Embeddingها یا جستجو |
| توهم | بالا | **پایین** | بالا | نادیده‌گرفتن بافتار توسط LLM، مشکل در Prompt |
| پاسخ حاشیه‌ای | بالا | بالا | **پایین** | ابهام در پرسش، ایندکس اشتباه |
| شکست کامل | **پایین** | **پایین** | **پایین** | مشکل اساسی در پایپ‌لاین |

---

<a id="ragas-framework-and-metrics"></a>

## فریم‌ورک و معیارهای RAGAS

ابزار RAGAS مخفف (Retrieval Augmented Generation Assessment) پرکاربردترین فریم‌ورک ارزیابی متن‌باز برای RAG است که معیارهای بدون مرجع ارائه می‌دهد که نیازی به پاسخ‌های واقعیت پایه (Ground-truth) ندارند.

**نکته مربوط به نگهداری:** نسخه v0.4.4 (۱۴ نوامبر ۲۰۲۶) را اجرا کنید که نخستین انتشار پس از ده ماه از ریپازیتوری اکنون مستقر در vibrantlabsai/ragas است. این نسخه مشکل شکست در نصب تازه با langchain-community 0.4 را برطرف می‌کند، از مدل‌های کنونی OpenAI و Claude پشتیبانی می‌نماید، و آسیب‌پذیری CVE-2026-6587 را اصلاح می‌کند که به معیارهای چندوجهی اجازه می‌داد نشانی‌های اینترنتی داخلی را واکشی کنند یا تصاویر محلی نام‌برده‌شده در `retrieved_contexts` را بخوانند. یک انتشار به معنای تداوم منظم نیست و تا ۱۶ دسامبر هیچ کامیتی پس از آن ثبت نشده بود. تعاریف معیارهای زیر همچنان معتبر هستند، اما بهتر است نسخه آن را تثبیت (Pin) کنید، Promptهایی را که به آن‌ها وابسته هستید Vendor کنید، و یک جایگزین تحت پشتیبانی و فعال (مانند DeepEval یا ارزیاب‌های بومی پلتفرم رهگیری خود) را آماده نگه دارید تا در صورت بروز ناسازگاری ناشی از تغییرات مدل یا SDK، سیستم مختل نشود.

### معیارهای اصلی RAGAS

<div dir="ltr">

```
  RAGAS Metric Suite (v0.2+)
  |
  +-- Retrieval Metrics
  |     +-- Context Precision: Are relevant docs ranked higher?
  |     +-- Context Recall: Did we find all relevant docs?
  |     +-- Context Entities Recall: Did we capture key entities?
  |     +-- Context Relevance: Is retrieved context pertinent?
  |
  +-- Generation Metrics
  |     +-- Faithfulness: Are claims supported by context?
  |     +-- Answer Relevance: Does the answer address the query?
  |     +-- Answer Correctness: Does the answer match ground truth?
  |     +-- Answer Similarity: Semantic overlap with reference answer
  |
  +-- Noise & Robustness
  |     +-- Noise Sensitivity: How much does irrelevant context hurt?
  |
  +-- Multi-Modal (2025+)
        +-- Multimodal Faithfulness: Claims supported by images + text?
        +-- Multimodal Relevance: Are retrieved images relevant?
```

</div>

### نحوه عملکرد وفاداری (Faithfulness) در RAGAS (در پشت صحنه)

<div dir="ltr">

```
Step 1: Claim Extraction
  Answer: "Revenue grew 15% in Q3, driven by APAC expansion
           and the new enterprise tier launched in July."

  Claims:
    c1: "Revenue grew 15% in Q3"
    c2: "Growth was driven by APAC expansion"
    c3: "Growth was driven by the new enterprise tier"
    c4: "The enterprise tier was launched in July"

Step 2: Evidence Matching (per claim)
  c1: Found in Context chunk 3 --> SUPPORTED
  c2: Found in Context chunk 1 --> SUPPORTED
  c3: Not found in any context --> UNSUPPORTED
  c4: Context says "August" not "July" --> CONTRADICTED

Step 3: Score Calculation
  Faithfulness = supported / total = 2/4 = 0.50
```

</div>

### نحوه عملکرد دقت بافتار (Context Precision) در RAGAS

<div dir="ltr">

```
  Retrieved chunks ranked by retriever score:
    Rank 1: Chunk about Q3 revenue    --> Relevant (v_1 = 1)
    Rank 2: Chunk about company history --> Not relevant (v_2 = 0)
    Rank 3: Chunk about Q3 expenses   --> Relevant (v_3 = 1)
    Rank 4: Chunk about office locations --> Not relevant (v_4 = 0)

  Context Precision@K:
    Precision@1 = 1/1 = 1.0
    Precision@2 = 1/2 = 0.5
    Precision@3 = 2/3 = 0.67
    Precision@4 = 2/4 = 0.5

  Average Precision = (1.0*1 + 0.5*0 + 0.67*1 + 0.5*0) / 2
                    = (1.0 + 0.67) / 2 = 0.835
```

</div>

### معیارهای RAGAS در مقایسه با معیارهای مبتنی بر واقعیت پایه

| معیار | به واقعیت پایه نیاز دارد؟ | چه چیزی را اندازه‌گیری می‌کند |
|--------|-------------------|------------------|
| وفاداری (Faithfulness) | خیر | ادعاهای پشتیبانی‌شده توسط بافتار |
| ارتباط بافتار (Context Relevance) | خیر | ارتباط Chunkهای بازیابی‌شده |
| ارتباط پاسخ (Answer Relevance) | خیر | پوشش پرسش توسط پاسخ |
| بازخوانی بافتار (Context Recall) | **بله** | میزان پوشش پاسخ مرجع |
| صحت پاسخ (Answer Correctness) | **بله** | تطابق با پاسخ مرجع |
| شباهت پاسخ (Answer Similarity) | **بله** | هم‌پوشانی معنایی با پاسخ مرجع |

**بینش**: برای تکرار و پیشرفت سریع، با معیارهای بدون مرجع (وفاداری، ارتباط بافتار، ارتباط پاسخ) شروع کنید. پس از دستیابی به یک مجموعه آزمون مرجع برای آزمون رگرسیون، معیارهای مبتنی بر واقعیت پایه را اضافه کنید.

---

<a id="component-level-evaluation"></a>

## ارزیابی در سطح مؤلفه

سه‌گانه RAG سیستم را به‌صورت سرتاسری ارزیابی می‌کند. ارزیابی در سطح مؤلفه، هر مرحله را جداسازی می‌کند تا محل دقیق خطاها و شکست‌ها مشخص شود.

### ارزیابی بازیاب (Retriever)

<div dir="ltr">

```
  Query Set (100+ queries with known relevant documents)
        |
        v
  Run Retriever --> Retrieved docs per query
        |
        v
  Compare against ground truth relevance labels
        |
        v
  Metrics:
    +-- Recall@K: What fraction of relevant docs are in the top K?
    +-- MRR (Mean Reciprocal Rank): How high is the first relevant doc?
    +-- NDCG@K: Quality-weighted ranking metric
    +-- Precision@K: What fraction of top K are relevant?
```

</div>

**بنچمارک‌های کلیدی بازیاب**:

| معیار | حداقل آستانه | خوب | عالی |
|--------|------------------|------|-----------|
| Recall@10 | 0.70 | 0.85 | 0.95+ |
| MRR | 0.50 | 0.70 | 0.85+ |
| NDCG@10 | 0.50 | 0.70 | 0.85+ |
| Precision@5 | 0.40 | 0.60 | 0.80+ |

<a id="separate-the-embedder-from-the-index"></a>

### تفکیک تعبیه‌ساز (Embedder) از ایندکس

عدم موفقیت در بازیابی می‌تواند ناشی از دو بخش مجزا باشد و هر یک نیازمند آزمون‌های متفاوتی هستند:

| پرسش | معیار | واقعیت پایه | راه‌حل در صورت شکست |
|----------|--------|--------------|-----------------|
| آیا **تعبیه‌ساز (Embedder)** رتبه بالایی به Chunk درست اختصاص داده است؟ | معیار Recall@K با kNN **دقیق** (Brute-force) | برچسب‌های ارتباط انسانی | مدل، Chunking، بافتاردهی (Contextualization) |
| آیا **ایندکس ANN** همان مواردی را که kNN دقیق برمی‌گرداند بازگردانده است؟ | معیار ANN recall@K در برابر kNN دقیق | همسایه‌های دقیق، بدون نیاز به برچسب | پارامترهای ایندکس (`ef`، probes)، کوانتیزاسیون، امتیازدهی مجدد (Rescoring) |

هر دو آزمون را روی پرسش‌های یکسان اجرا کنید. اگر بازخوانی kNN دقیق مشکلی ندارد اما بازخوانی ANN برابر 0.85 است، ارتقای Embedding هیچ کمکی نخواهد کرد. کوانتیزاسیون این آزمون را الزامی می‌کند: طرح‌های مبتنی بر چرخش ۱ تا ۴ بیتی که پایگاه‌های داده برداری (Vector Databases) در سال ۲۰۲۶ اضافه کردند (مانند TurboQuant و Turbo4 در Qdrant، و پیش‌نمایش ۴ بیتی RQ در Weaviate)، بازخوانی را فدای حافظه می‌کنند و به جای اینکه حالت پیش‌فرض باشند، به‌صورت اختیاری (Opt-in) یا پیش‌نمایش ارائه می‌شوند. ارتقای موتورها نیز می‌تواند این عدد را تغییر دهد: نسخه pgvector 1.0.0 (۸ دسامبر ۲۰۲۶) مقدار پیش‌فرض `probes` در IVFFlat را از 1 به `sqrt(lists)` تغییر داد و اسکن‌های تکراری (iterative scans) را در HNSW فعال کرد؛ بنابراین پیش و پس از ارتقا، بازخوانی و تاخیر (Latency) الگوریتم ANN را دوباره اندازه‌گیری کنید.

برای بررسی رفتار ایندکس در مقیاسی که نمی‌توانید آن را برچسب‌گذاری کنید، از یک بنچمارک باز با واقعیت پایه دقیق استفاده کنید. مجموعه Qdrant-FineWeb-10B (۱ سپتامبر ۲۰۲۶) شامل ۱۰.۰۷ میلیارد بردار متراکم به‌علاوه ۱۰.۰۷ میلیارد بردار تنک و ۱۰۰٬۰۰۰ پرسش با ۱٬۰۰۰ همسایه برتر دقیق است؛ مجموعه همراه آن، PubMed-Multi-Vector، بازیابی متراکم، تنک و سبک ColBERT را روی همان پیکره مقایسه می‌کند. ادعاهای شرکت‌های ارائه‌دهنده درباره تاخیر (Latency) که با ۱۰ میلیون بردار، با top-k کم‌عمق و بدون فیلتر اندازه‌گیری شده‌اند، اطلاعات چندانی درباره یک پرسش فیلترشده با top-100 در مقیاس یک میلیارد بردار به شما نمی‌دهند.

**لیدربوردهای عمومی تنها پیش‌فرض‌های اولیه هستند، نه نتایج قطعی.** امتیازهای MTEB می‌توانند به دلیل آموزش مدل‌ها روی داده‌هایی که با مجموعه‌های آزمون عمومی هم‌پوشانی دارند، بیش از حد واقعی (متورم) باشند. بنچمارک RTEB (ارائه‌شده توسط تیم MTEB، اکتبر ۲۰۲۵) دیتاست‌های باز را با مجموعه‌های خصوصی کنارگذاشته‌شده (Held-out) که توسط نگه‌دارندگان ارزیابی می‌شوند ترکیب می‌کند، که آن را به فیلتر بهتری برای انتخاب اولیه تبدیل می‌سازد؛ انویدیا گزارش می‌دهد که مدل Nemotron 3 Embed 8B (با وزن‌های باز، OpenMDW-1.1) با امتیاز 78.5 در رتبه اول RTEB Multilingual قرار دارد (گزارش‌شده توسط ارائه‌دهنده، ژوئیه ۲۰۲۶). فهرست نهایی خود را از RTEB انتخاب کنید و سپس بر اساس مجموعه مرجع اختصاصی خود تصمیم بگیرید.

### ارزیابی مولد (Generator)

با ثابت نگه‌داشتن بافتار بازیابی و تغییردادن تنها بخش تولید متن، عملکرد مولد را ایزوله کنید.

<div dir="ltr">

```
  Fixed Context (known relevant chunks)
  + Query
        |
        v
  Run Generator --> Answer
        |
        v
  Metrics:
    +-- Faithfulness (RAGAS): Does it stay grounded?
    +-- Completeness: Does it cover all relevant info in context?
    +-- Conciseness: Is it appropriately brief?
    +-- Format Compliance: Does it follow the expected output format?
    +-- Citation Accuracy: Do citations point to the right chunks?
```

</div>

### ارزیابی رتبه‌بندی مجدد (Reranker)

<div dir="ltr">

```
  Query + Initial retrieval results (e.g., top 100 from BM25)
        |
        v
  Run Reranker --> Reranked results
        |
        v
  Metrics:
    +-- NDCG improvement: Did reranking move relevant docs up?
    +-- Recall preservation: Did reranking lose any relevant docs?
    +-- Latency: What did reranking add to query time?
```

</div>

---

<a id="llm-as-judge-for-rag"></a>

## استفاده از LLM به‌عنوان داور (LLM-as-Judge) برای RAG

استفاده از یک LLM برای ارزیابی خروجی LLM دیگر، پارادایم غالب در ارزیابی است. این روش در مقیاس‌هایی که ارزیابی انسانی ممکن نیست به‌خوبی مقیاس‌پذیر می‌شود، اما سوگیری‌های شناخته‌شده‌ای دارد.

### نحوه عملکرد

<div dir="ltr">

```
  Evaluation Prompt Template:
  +------------------------------------------------------------------+
  | You are evaluating a RAG system. Given:                           |
  | - User Query: {query}                                             |
  | - Retrieved Context: {context}                                    |
  | - Generated Answer: {answer}                                      |
  |                                                                    |
  | Rate the following on a scale of 1-5:                             |
  | 1. Faithfulness: Are all claims in the answer supported by        |
  |    the context? (1=hallucinated, 5=fully grounded)                |
  | 2. Relevance: Does the answer address the user's question?        |
  |    (1=off-topic, 5=directly answers)                              |
  | 3. Completeness: Does the answer cover all relevant info?         |
  |    (1=missing key info, 5=comprehensive)                          |
  |                                                                    |
  | Provide scores and brief justifications in JSON.                  |
  +------------------------------------------------------------------+
```

</div>

### سوگیری‌های شناخته‌شده و روش‌های کاهش آن‌ها

| سوگیری | توضیحات | روش کاهش (Mitigation) |
|------|-------------|------------|
| **اطناب (Verbosity)** | داوران LLM پاسخ‌های طولانی‌تر را ترجیح می‌دهند | نرمال‌سازی امتیازها بر اساس طول پاسخ؛ افزودن جریمه برای عدم ایجاز |
| **ترجیح خود (Self-preference)** | مدل GPT-4 به پاسخ‌های خودش امتیاز بالاتری می‌دهد | استفاده از یک مدل داور متفاوت از مدل مولد |
| **موقعیت (Position)** | گزینه اول در مقایسه‌های A/B امتیاز بالاتری می‌گیرد | تصادفی‌سازی ترتیب نمایش گزینه‌ها |
| **چاپلوسی (Sycophancy)** | داور با سیستمی که ارزیابی می‌شود موافقت می‌کند | استفاده از شیوه‌نامه‌های ارزیابی (Rubrics) ساختاریافته با معیارهای مشخص |
| **اغماض و سهل‌گیری (Leniency)** | مدل‌های LLM به‌ندرت امتیازی کمتر از 3/5 می‌دهند | استفاده از مقیاس دودویی (قبول/رد) به جای مقیاس لیکرت |

### بهترین شیوه‌ها برای استفاده از LLM به‌عنوان داور

۱. **استفاده از تصمیم‌گیری‌های دودویی به جای مقیاس‌ها**: عبارت «آیا این ادعا پشتیبانی می‌شود؟ بله/خیر» بسیار قابل‌اعتمادتر از «میزان پشتیبانی را از ۱ تا ۵ رتبه‌بندی کنید» است.
۲. **تجزیه به ارزیابی‌های اتمیک**: در هر مرحله فقط یک ادعا یا یک بُعد را ارزیابی کنید.
۳. **الزام به ارائه شواهد**: داور را ملزم کنید تا به بخش خاصی از بافتار که ادعا را پشتیبانی یا نقض می‌کند، استناد کند.
۴. **کالیبراسیون با توافق انسانی**: بیش از ۱۰۰ نمونه را توسط هر دو داور LLM و داوران انسانی بررسی کنید. ضریب کاپای کوهن (Cohen's Kappa) را اندازه‌گیری کنید. هدف: بیش از 0.7. اگر برچسب‌گذاران شما موارد متفاوتی را برچسب زده‌اند و هم‌پوشانی ندارند، روش AltRA-Test (مقاله arXiv 2611.26073، نوامبر ۲۰۲۶) یک آزمون عدم کهتری (non-inferiority test) ارائه می‌دهد که اغلب تنها به حدود ۱۰۰ نمونه نیاز دارد؛ در آزمایش‌های آن، داوران LLM تقریباً در نیمی از پیکربندی‌ها قبول شدند.
۵. **استفاده از مدلی قدرتمند برای کالیبراسیون و مدلی ارزان برای حجم بالا**: از یک داور پیشرو (مانند Claude Opus 5.5 یا GPT-6.2 Sol) برای مجموعه کالیبراسیون توافق انسانی و CI استفاده کنید؛ پس از آنکه یک مدل کوچک در آن مجموعه با احکام داور پیشرو همخوانی پیدا کرد، از آن برای ترافیک نمونه‌برداری‌شده محیط عملیاتی استفاده نمایید. هرگز از همان مدلی که پاسخ را تولید کرده است به‌عنوان داور استفاده نکنید.
۶. **نسخه‌بندی و پین کردن مدل داور**: تعویض داور به‌منزله تغییر خودِ معیار است. مدل Claude Sonnet 4.5 در ۳۰ نوامبر ۲۰۲۶ پاسخ‌گویی در Claude API را متوقف کرد، و Claude Haiku 4.5 در ۲۲ فوریه ۲۰۲۷ (زمان‌بندی‌شده) از Microsoft Foundry خارج می‌شود؛ بنابراین همین حالا برای این جابه‌جایی برنامه‌ریزی کنید. جایگزین کوچک و بدیهی آن، یعنی Claude Haiku 5.5، یک جایگزین مستقیم نیست: این مدل پارامترهای `temperature`، `top_p`، `top_k` و پیش‌تکمیل دستیار (assistant prefill) را با خطای 400 رد می‌کند، و Tokenizer آن برای همان متن حدود ۳۰٪ Tokenهای بیشتری می‌شمارد. پیش از مقایسه نمرات در طول این جابه‌جایی، کالیبراسیون توافق انسانی را مجدداً اجرا کرده و آستانه‌ها را دوباره مبناگذاری (Re-baseline) کنید.

### رده سومی از داوران: مدل‌های تصمیم‌گیری نوع‌دار (Typed Decision Models)

بسیاری از بررسی‌های RAG دودویی هستند («آیا این ادعا پشتیبانی می‌شود؟ بله/خیر»)، و دسته‌ای از مدل‌های ارائه‌شده در سال ۲۰۲۶ دقیقاً همین خروجی را بدون تولید متن برمی‌گردانند: یک بله/خیر، انتخاب یا امتیاز نوع‌دار به همراه احتمال، که صورت‌حساب آن بر اساس ورودی محاسبه می‌شود. گزینه‌های اصلی میزبانی‌شده عبارتند از Decisions API شرکت OpenAI (فقط `gpt-6-luna`، با نرخ ۰.۱۰ دلار به ازای هر ۱ میلیون Token ورودی)، مدل Gemini Decision 2 گوگل (۱۵ دسامبر ۲۰۲۶، نسخه `v1beta`، با نرخ ۰.۱۰ دلار)، مدل **Jev** 1.14 متعلق به TypeSafe (سلف‌سرویس، ۰.۰۴۲ دلار) و Microsoft-Decision-1.1 در Foundry (۰.۰۴۲ دلار). ابزارهای LangSmith، Langfuse، Braintrust، Opik و DeepEval مدل Jev را ادغام کرده‌اند. قراردادها، قیمت‌ها، بنچمارک‌ها و حالت‌های شکست در فصل [مدل‌های تصمیم‌گیری و Decision APIها](../02-model-landscape/05-decision-models-and-decision-apis.md) آمده است؛ این بخش تنها به پرسش داوری RAG می‌پردازد.

| | داور LLM پیشرو | داور LLM کوچک | داور مدل تصمیم‌گیری |
|---|---|---|---|
| **نمونه** | Claude Opus 5.5, GPT-6.2 Sol | GPT-6 Luna, Claude Haiku 5.5 | OpenAI Decisions API, Gemini Decision 2, Jev |
| **خروجی** | حکم به همراه توجیه متنی | حکم به همراه توجیه | تصمیم نوع‌دار به همراه احتمال؛ بدون توجیه متنی، و بدون پاسخ «اطلاعات کافی نیست» مگر آنکه خودتان آن گزینه را اضافه کنید |
| **مناسب برای** | کالیبراسیون، CI، موارد مبهم، داوری صحت بدون مرجع | ترافیک نمونه‌برداری‌شده عملیاتی | بررسی دودویی در برابر یک متن منبع، مرجع یا چک‌لیست روی ۱۰۰٪ ترافیک |
| **ناتوان در** | حجم بالا با هزینه اندک | دشوارترین موارد حاشیه‌ای | استخراج ادعا، تولید پرسش، نقد با پاسخ باز |

**چیزی برای مقایسه در اختیار آن بگذارید.** مدل‌های تصمیم‌گیری هنگامی که مجبورند صحت پاسخ را خودشان استنباط کنند، سهل‌گیر هستند. روی ۹۷ پرسش که همه تنظیمات بسته پاسخ را می‌دانستند (مقاله arXiv 2612.12159، دسامبر ۲۰۲۶)، مدل Jev توانست ۶۳.۴٪ از پاسخ‌های غلط را رد کند و Decisions API شرکت OpenAI (آزموده‌شده در بتا) ۶۲.۷٪، در مقایسه با ۹۳.۷٪ برای GPT-6 Luna همراه با استدلال. با در اختیار داشتن یک پاسخ مرجع قابل اعتماد، هر چهار داور آزمایش‌شده بیش از ۹۰٪ موارد غلط را رد کردند. این ویژگی با RAG همخوانی خوبی دارد: وفاداری (Faithfulness) می‌پرسد آیا یک بخش از متن از یک ادعا پشتیبانی می‌کند یا نه، که بررسی در برابر یک مرجع است. اما صحت پاسخ بدون پاسخ طلایی چنین نیست.

**ارتقا از یک داور ارزان‌قیمت به یک داور گران‌قیمت در هزینه‌ها صرفه‌جویی می‌کند، اما خطاهای همبسته (Correlated errors) را شناسایی نمی‌کند.** پژوهش Rao و Callison-Burch (مقاله arXiv 2609.29769) نشان داد که هزینه داوران LLM مبتنی بر شیوه‌نامه، ۱۶ تا ۳۲۵ برابر بیشتر از Jev است در حالی که دقت آن‌ها حداکثر در ۸ مورد از ۲۷ مقایسه تفاوت معناداری داشت؛ اما در خطاهایی که Jev بالاترین اطمینان را به آن‌ها داشت، حدود ۹۶٪ از احکام LLM همان پاسخ نادرست را تکرار کردند و هیچ ساختار آبشاری نتوانست بهتر از بهترین داور تکی با بیش از ۲.۷ امتیاز عمل کند. تنها یک بخش برچسب‌گذاری‌شده توسط انسان این خطاها را شناسایی می‌کند.

پیش از اعتماد به یک مدل تصمیم‌گیری برای وفاداری یا ارتباط بافتار:
- **در طول‌های بافتار خودتان آن را آزمایش کنید.** وضعیت نامرتبط طولانی یکی از نقاط ضعفی است که خود TypeSafe فهرست می‌کند، و یک بافتار طولانی بازیابی‌شده دقیقاً همین است.
- **گزینه «شواهد ناکافی» را اضافه کنید** و بازخوانی (recall) آن را اندازه بگیرید. بخش [بررسی کفایت شواهد در Agentic RAG](08-agentic-rag.md#adaptive-retrieval-effort) را ببینید.
- **آستانه‌ها را به ازای هر مدل و هر پرسش تنظیم کنید.** کالیبراسیون نادرست در هر دو جهت رخ می‌دهد: بنچمارک TypedBench (مقاله arXiv 2610.11392) دریافت که Jev 1.13 در پرسش‌های اصلی خط‌مشی دچار کم‌اطمینانی (underconfident) و در یک وظیفه اضافه‌شده دچار بیش‌اطمینانی (overconfident) است. پس از هر تغییر در مدل، کوانتیزاسیون یا موتور، آستانه‌ها را دوباره برازش کنید.

---

<a id="building-golden-test-sets"></a>

## ساخت مجموعه‌های آزمون مرجع (Golden Test Sets)

یک مجموعه آزمون مرجع، مجموعه‌ای گلچین‌شده و نسخه‌بندی‌شده از سه‌گانه‌های (پرسش، بافتار مورد انتظار، پاسخ مورد انتظار) یا (query, expected_context, expected_answer) است که به‌عنوان واقعیت پایه برای آزمون رگرسیون عمل می‌کند.

### فرایند ساخت

<div dir="ltr">

```
  Step 1: Seed Collection
  +-------------------------------------------------------+
  | Source production queries (logs, support tickets)       |
  | Target: 200-500 diverse queries                        |
  | Coverage: all topics, question types, difficulty levels |
  +-------------------------------------------------------+
            |
            v
  Step 2: Synthetic Augmentation
  +-------------------------------------------------------+
  | Use RAGAS or DataMorgana to generate additional queries |
  | from your corpus:                                       |
  |   - Simple factual questions (40%)                     |
  |   - Multi-hop reasoning questions (25%)                |
  |   - Conditional/comparative questions (20%)            |
  |   - Adversarial/edge cases (15%)                       |
  +-------------------------------------------------------+
            |
            v
  Step 3: Human Annotation
  +-------------------------------------------------------+
  | For each query, annotate:                               |
  |   - Expected relevant document IDs (for retrieval eval) |
  |   - Reference answer (for generation eval)              |
  |   - Difficulty label (easy / medium / hard)             |
  |   - Category tags (topic, question type)                |
  +-------------------------------------------------------+
            |
            v
  Step 4: Versioning and Freezing
  +-------------------------------------------------------+
  | Store in version control (golden_set_v3.json)           |
  | FREEZE the set for each evaluation cycle                |
  | Never modify a frozen set; create a new version         |
  +-------------------------------------------------------+
```

</div>

### راهنمای ترکیب مجموعه مرجع

| نوع پرسش | درصد | هدف |
|--------------|-----------|---------|
| واقعی و ساده | ۴۰٪ | خط پایه: باید همیشه قبول شود |
| استدلال چندمرحله‌ای (Multi-hop) | ۲۵٪ | آزمون بازیابی چندسندی |
| مقایسه‌ای | ۱۵٪ | آزمون بازیابی اسناد مرتبط متعدد |
| زمانی (Temporal) | ۱۰٪ | آزمون مدیریت محتوای تاریخ‌دار/نسخه‌بندی‌شده |
| خصمانه (Adversarial) | ۱۰٪ | آزمون پایداری و تاب‌آوری (غیرقابل پاسخ، خارج از محدوده) |

### تولید آزمون ساختگی با RAGAS

<div dir="ltr">

```python
# Generate synthetic test queries from your corpus (RAGAS 0.2+ API;
# the 0.1-era ragas.testset.generator / evolutions imports no longer exist)
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from ragas.llms import LangchainLLMWrapper
from ragas.embeddings import LangchainEmbeddingsWrapper
from ragas.testset import TestsetGenerator
from ragas.testset.synthesizers import (
    SingleHopSpecificQuerySynthesizer,
    MultiHopSpecificQuerySynthesizer,
    MultiHopAbstractQuerySynthesizer,
)

# Current OpenAI models need ragas 0.4.4 or later
generator_llm = LangchainLLMWrapper(ChatOpenAI(model="gpt-6-luna"))
generator_embeddings = LangchainEmbeddingsWrapper(
    OpenAIEmbeddings(model="text-embedding-3-large")
)
generator = TestsetGenerator(llm=generator_llm, embedding_model=generator_embeddings)

query_distribution = [
    (SingleHopSpecificQuerySynthesizer(llm=generator_llm), 0.40),
    (MultiHopSpecificQuerySynthesizer(llm=generator_llm), 0.35),
    (MultiHopAbstractQuerySynthesizer(llm=generator_llm), 0.25),
]
testset = generator.generate_with_langchain_docs(
    load_documents("./knowledge_base/"),
    testset_size=200,
    query_distribution=query_distribution,
)
# CRITICAL: Always human-review synthetic data before using as ground truth
testset.to_pandas().to_csv("golden_set_draft_v4.csv")
```

</div>

**هشدار**: مجموعه‌های آزمون ساختگی نقطه شروع هستند، نه مقصد نهایی. همواره نتایج را با بازبینی انسانی اعتبارسنجی کنید تا از آزمودن سیستم در برابر الگوهای مصنوعی (Artifacts) مدل مولد جلوگیری شود.

---

<a id="automated-regression-testing"></a>

## تست رگرسیون خودکار (Automated Regression Testing)

هرگونه تغییر در پایپ‌لاین RAG (مانند Embeddingهای جدید، اندازه Chunk، ویرایش Prompt، یا تعویض Reranker) پیش از استقرار (Deployment) به تست رگرسیون خودکار نیاز دارد.

### یکپارچه‌سازی با CI/CD (CI/CD Integration)

<div dir="ltr">

```
  PR (RAG change) --> CI: Load golden set --> Run pipeline --> Compute metrics
                          --> Compare vs. baseline --> FAIL if drop > 5%, WARN if > 2%
                          --> Post metrics table as PR comment
```

</div>

### گیت‌های کیفیت (Quality Gates)

| متریک | حداقل مطلق (Absolute Minimum) | آستانه رگرسیون (Regression Threshold) |
|--------|-----------------|---------------------|
| Recall@10 | 0.85 | ۵٪ افت نسبت به خط مبنا (Baseline) |
| MRR | 0.70 | ۵٪ افت |
| وفاداری (Faithfulness) | 0.80 | ۳٪ افت |
| ارتباط پاسخ (Answer Relevance) | 0.75 | ۵٪ افت |
| صحت پاسخ (Answer Correctness) | 0.70 | ۵٪ افت |

قرارگیری هر متریک پایین‌تر از حداقل مطلق خود، مانع از تایید و ادغام PR می‌شود. هرگونه رگرسیون فراتر از آستانه، هشداری را ایجاد کرده و پرس‌وجوهای خاصی را که کیفیت آن‌ها دچار افت شده است نشانه‌گذاری (Flag) می‌کند.

همین مجموعه آزمون را طبق یک برنامه زمان‌بندی‌شده روی محیط پروداکشن (Production) نیز اجرا کنید، نه فقط روی PRهای خودتان. **شناسه مدل پین‌شده به معنای رفتار تثبیت‌شده نیست**: در ۲۵ سپتامبر ۲۰۲۶، شرکت OpenAI یک باگ انکودینگ تصویر را در GPT-6 Sol و GPT-6 Luna با وجود تغییر نیافتن شناسه‌های مدل برطرف کرد و از مشتریان خواست که ارزیابی‌های تصویری را مجدداً اجرا کنند. امتیازهای RAG وابسته به تصویر که پیش از این اصلاح اندازه‌گیری شده‌اند، ممکن است به جای عملکرد پایپ‌لاین شما، بازتاب‌دهنده همان نقص باشند. شناسه‌ها نیز تغییر مسیر (reroute) می‌یابند: گوگل از ۱ دسامبر ۲۰۲۶ درخواست‌های `gemini-2.5-pro` را به `gemini-3.8-flash` و از ۱۵ دسامبر در Gemini API درخواست‌های `gemini-4-argon` را به `gemini-4-carbon` هدایت می‌کند؛ بنابراین یک رشته شناسه مدل داور (Judge string) ممکن است همچنان کار کند در حالی که مدل پشت آن تغییر کرده است. نسخه مدلی را که در پاسخ گزارش می‌شود لاگ کنید، نه فقط نسخه‌ای که خودتان درخواست داده‌اید.

---

<a id="production-monitoring"></a>

## مانیتورینگ پروداکشن (Production Monitoring)

ارزیابی آفلاین ضروری است اما کافی نیست. پرس‌وجوهای محیط پروداکشن با مجموعه‌های آزمون متفاوت هستند و با تغییر پیکره متنی (Corpus)، کیفیت بازیابی می‌تواند در طول زمان دچار افت شود.

### سیگنال‌های کلیدی پروداکشن (Key Production Signals)

| سیگنال | چه چیزی را شناسایی می‌کند | نحوه اندازه‌گیری |
|--------|----------------|----------------|
| **نرخ بازیابی خالی (Empty Retrieval Rate)** | پرس‌وجوهای فاقد نتایج مرتبط | درصد پرس‌وجوهایی که در آن‌ها شباهت top-1 کمتر از آستانه است |
| **انحراف امتیاز شباهت (Similarity Score Drift)** | افت کیفیت Embedding یا پیکره متنی (Corpus) | ردیابی میانگین شباهت در طول زمان؛ هشدار در صورت افت |
| **نمونه‌گیری وفاداری (Faithfulness Sampling)** | نرخ توهم (Hallucination) در پروداکشن | اجرای داوری با LLM (روش LLM-as-judge) روی نمونه تصادفی ۵ تا ۱۰ درصدی |
| **همبستگی بازخورد کاربر (User Feedback Correlation)** | تطابق داشتن یا نداشتن متریک‌ها با کیفیت واقعی | مقایسه لایک/دیس‌لایک (Thumbs-up/down) با امتیازهای خودکار |
| **تاخیر صدک ۹۹ (Latency P99)** | افت کارایی و عملکرد | ردیابی تاخیر (Latency) بازیابی + تولید پاسخ |
| **میزان مصرف Token (Token Usage)** | انحراف و تغییرات هزینه | نظارت بر میانگین Tokenهای کانتکست به ازای هر پرس‌وجو |

### انحراف کیفیت بازیابی (Retrieval Quality Drift)

انحراف (Drift) زمانی رخ می‌دهد که پیکره متنی (Corpus) تغییر کند اما Embeddingها، Chunkها یا Promptها همگام با آن به‌روز نشوند. چهار سناریوی رایج عبارتند از: (۱) اسناد جدید با دایره واژگان متفاوت باعث عدم تطابق در فضای برداری Embedding می‌شوند (رفع مشکل: تولید مجدد Embedding برای مجموعه‌های تحت تأثیر)؛ (۲) الگوی پرس‌وجوهای کاربران به سمت موضوعاتی تغییر می‌کند که محتوایی برای آن‌ها وجود ندارد (شناسایی از طریق مانیتورینگ نرخ بازیابی خالی)؛ (۳) محتوای قدیمی و بیات پاسخ‌های منسوخ برمی‌گرداند (رفع مشکل: افزودن متادیتای تازگی محتوا و اولویت دادن به اسناد جدیدتر)؛ (۴) به‌روزرسانی مدل‌های Embedding توزیع شباهت را تغییر می‌دهد (رفع مشکل: کالیبراسیون مجدد تمامی آستانه‌ها پس از تغییرات مدل).

---

<a id="cost-of-evaluation-at-scale"></a>

## هزینه ارزیابی در مقیاس بالا (Cost of Evaluation at Scale)

ارزیابی به روش LLM به عنوان داور (LLM-as-judge) بسیار قدرتمند اما پرهزینه است. درک ساختار هزینه‌ها برای بودجه‌بندی امری حیاتی است.

### هزینه به ازای هر پرس‌وجو (سه‌گانه کامل RAG)

قیمت‌های رسمی در ۱۶ دسامبر ۲۰۲۶، با فرض اینکه ۹۰٪ از Tokenها ورودی و ۱۰٪ خروجی باشند، بدون احتساب Tokenهای استدلال (Reasoning tokens):

| متریک | فراخوانی‌های LLM | واحدهای Token | Claude Opus 5.5 ($4 / $20) | مدل Claude Sonnet 5.5 یا GPT-6.2 Sol ($2 / $10) | مدل GPT-6 Luna یا Claude Haiku 5.5 ($0.10 / $0.50) |
|--------|-----------|--------|----------------------------|-------------------------------------------|------------------------------------------------|
| وفاداری (Faithfulness) | ۳~ (استخراج + راستی‌آزمایی) | 3k~ | $0.017 | $0.0084 | $0.00042 |
| ارتباط کانتکست (Context Relevance) | ۵~ (به ازای هر Chunk) | 2.5k~ | $0.014 | $0.0070 | $0.00035 |
| ارتباط پاسخ (Answer Relevance) | ۲~ (تولید سوال) | 1.6k~ | $0.009 | $0.0045 | $0.00022 |
| **سه‌گانه کامل (Full Triad)** | **~۱۰** | **~7k** | **~$0.04** | **~$0.02** | **~$0.001** |

قیمت Haiku 5.5 تنها تا زمانی معتبر است که یک Prompt (با احتساب خواندن و نوشتن حافظه کش) در حد یا زیر ۱۰۰ هزار Token باقی بماند. Promptهای داوری بسیار پایین‌تر از این حد قرار دارند، اما Tokenizer آن برای همان متن، حدود ۳۰٪ Tokenهای بیشتری نسبت به Haiku 4.5 می‌شمارد؛ بنابراین به جای فرض برابری با Luna، تعداد Tokenهای واقعی آن را اندازه‌گیری کنید.

دو نکته مهم، رقم واقعی قبض نهایی را تغییر می‌دهند: اول اینکه Claude Opus 5.5 نمی‌تواند بدون تفکر (Thinking غیرفعال) اجرا شود (میزان تلاش یا Effort پیش‌فرض آن `medium` است)، بنابراین تلاش را برای فراخوانی‌های داوری روی `low` تنظیم کنید و Tokenهای استدلال را اندازه بگیرید. دوم اینکه فراخوانی‌های راستی‌آزمایی باینری (Binary verification) را می‌توان به یک داور مدل تصمیم‌گیری (Decision-model judge) منتقل کرد (حداکثر حدود ۰.۰۰۰۲ دلار به ازای هر پرس‌وجو با نرخ ۰.۰۴۲ دلار Jev به ازای هر ۱ میلیون Token ورودی، یا ۰.۰۰۰۵ دلار با نرخ ۰.۱۰ دلار که OpenAI و گوگل دریافت می‌کنند)، تا تنها استخراج ادعاها (Claim extraction) و تولید سوال روی مدل زایشی (Generative model) باقی بماند.

### استراتژی مقیاس‌پذیری (Scaling Strategy)

| نوع ارزیابی | تناوب / تکرار | حجم | مدل داور | هزینه ماهانه (۱۰ هزار پرس‌وجو در روز) |
|----------------|-----------|--------|-------------|-------------------------------|
| **رگرسیون CI** | به ازای هر PR | مجموعه طلایی (۵۰۰ پرس‌وجو) | پیشرو (Claude Opus 5.5 / GPT-6.2 Sol) | ۲۰$~ به ازای هر اجرا |
| **بچ شبانه (Nightly Batch)** | روزانه | ۱۰۰۰ پرس‌وجوی تصادفی پروداکشن | کوچک (GPT-6 Luna)، از طریق Batch API | ۱۵$~ در ماه |
| **نمونه پروداکشن** | بلادرنگ (Real-time) | ۵٪ از ترافیک (۵۰۰ مورد در روز) | کوچک (GPT-6 Luna) | ۱۵$~ در ماه |
| **وارسی عمیق (Deep Audit)** | هفتگی | مجموعه طلایی کامل + تحلیل | پیشرو (Frontier)، از طریق Batch API | ۴۵$~ در ماه |

ردیف‌های مدل پیشرو (Frontier) از قیمت‌های Claude Opus 5.5 استفاده می‌کنند؛ مدل GPT-6.2 Sol با قیمت ۲ دلار / ۱۰ دلار این هزینه‌ها را تقریباً به نصف کاهش می‌دهد.

**نکته کلیدی (Insight)**: هزینه داوری مدل در مقایسه با هزینه برچسب‌گذاری انسانی بسیار ناچیز است؛ اشتباه پرهزینه واقعی، استفاده از داور ارزانی است که با برچسب‌گذاران (Annotators) انسانی شما هم‌نظر نباشد. از یک مدل کوچک (GPT-6 Luna, Claude Haiku 5.5) برای نمونه‌گیری با حجم بالا تنها زمانی استفاده کنید که تطابق آن با مدل داور پیشرو (Frontier) روی مجموعه کالیبراسیون اثبات شده باشد، و مدل‌های Claude Opus 5.5 یا GPT-6.2 Sol را برای تست‌های CI و وارسی‌های عمیق اختصاص دهید. وظایف شبانه و هفتگی می‌توانند منتظر بمانند، بنابراین آن‌ها را از طریق یک Batch API با ۵۰٪ تخفیف اجرا کنید.

---

<a id="tools-comparison"></a>

## مقایسه ابزارها (Tools Comparison)

### نمای کلی فریم‌ورک‌ها (Framework Overview)

| ابزار | مناسب‌ترین برای | متن‌باز | نقطه قوت کلیدی | نقطه ضعف کلیدی |
|------|----------|------------|--------------|--------------|
| **RAGAS** | ارزیابی سریع RAG، داده‌های ساختگی (Synthetic) | بله | متریک‌های بی‌نیاز از مرجع (Reference-free)، پذیرش و کاربرد گسترده | نتایج متریک‌ها فاقد توضیحات هستند؛ آهنگ انتشار کند (نسخه v0.4.4 در نوامبر ۲۰۲۶ نخستین انتشار پس از ژانویه بود)، بنابراین نسخه آن را پین کنید |
| **DeepEval** | یکپارچه‌سازی با CI/CD، رویکرد TDD برای LLMها | بله | سازگار با pytest، امتیازهای خودتوضیح‌دهنده | راه‌اندازی سنگین‌تر |
| **TruLens** | ارزیابی سه‌گانه RAG، مشاهده‌پذیری (Observability) | بله | مبدع اصطلاح سه‌گانه RAG (RAG Triad)، قابلیت ردیابی (Tracing) خوب | توسعه و فعالیت کمتر |
| **UpTrain** | مانیتورینگ پروداکشن، شناسایی انحراف (Drift) | بله | ارزیابی ترکیبی (LLM + هیوریستیک)، هشدارهای انحراف | دقت رتبه‌بندی پایین‌تر |
| **Braintrust** | همکاری تیمی، ردیابی آزمایش‌ها | تجاری | بهترین UI/UX، مقایسه آزمایش‌ها | پولی بودن قابلیت‌های پیشرفته |
| **LangSmith** | ردیابی (Tracing)، ارزیابی‌ها، چرخه Trace به Fine-tuning | تجاری | عمیق‌ترین یکپارچگی با LangChain/LangGraph؛ قابلیت دریافت داده از طریق SDK و OTel برای سایر پشته‌های فناوری | قیمت‌گذاری مبتنی بر مصرف با LSU از اول اکتبر ۲۰۲۶ (هر 1 LSU = $1)؛ محدود شدن سوابق نگهداری طولانی‌مدت ردها (Extended-retention traces) در سرویس SaaS به ۱۸۰ روز (از ۱۴ سپتامبر ۲۰۲۶): مناسب برای لاگ حسابرسی (Audit log) نیست |
| **Langfuse** | ردیابی و ارزیابی‌های سلف‌هاست (Self-hosted) | بله | بومی OTel، با قابلیت برون‌بری (Exportable)؛ نسخه ۵ از Python SDK (از اکتبر ۲۰۲۶؛ به نسخه سرور v4.59.0 یا جدیدتر نیاز دارد و متدهای `api.scores_v3`، `set_current_trace_io()` و سایر فراخوانی‌های v4 را حذف کرده است، بنابراین `langfuse<5` را پین کنید یا کدهای نمونه v4 را پورت نمایید) | سلف‌هاست کردن نیازمند مدیریت ClickHouse، Redis و Object Storage در کنار Postgres است |
| **Arize Phoenix** | ردیابی سلف‌هاست + ارزیابی‌های RAG | سورس در دسترس (Elastic-2.0) | بومی OTel، نماهای قدرتمند برای بازیابی | پیوستن به Dynatrace از ۱ اکتبر ۲۰۲۶: نقشه راه و لایسنس آن را زیر نظر داشته باشید. کاربران سلف‌هاست به نسخه 23.0.0 یا جدیدتر (۱۱ دسامبر ۲۰۲۶) نیاز دارند که از ارسال کلیدهای ارائه‌دهنده توسط اعضای غیرادمین به میزبان خودشان جلوگیری می‌کند |
| **Promptfoo** | اعتبارسنجی‌ها (Assertions) در CI، تیم قرمز (Red-teaming) | بله (MIT) | مجموعه‌های آزمون توصیفی (Declarative)؛ جایگزین نام‌برده‌شده توسط OpenAI برای OpenAI Evals (متوقف‌شده در ۳۰ نوامبر ۲۰۲۶) | اکنون بخشی از OpenAI است (همچنان با مجوز MIT): بی‌طرفی نسبت به ارائه‌دهنده (Vendor neutrality) را مد نظر قرار دهید |

### چه زمانی از چه ابزاری استفاده کنیم؟ (When to Use What)

<div dir="ltr">

```
  Starting a new RAG project?
    --> RAGAS for quick baseline metrics + synthetic test generation

  Adding RAG eval to CI/CD?
    --> DeepEval (pytest integration, quality gates as assertions)

  Need production monitoring?
    --> UpTrain or Braintrust (drift detection, alerting)

  Want end-to-end observability?
    --> LangSmith or Braintrust (SaaS), Langfuse or Phoenix (self-hosted, OTel)

  Still on OpenAI Evals?
    --> The shutdown date was November 30, 2026: rebuild the suites in
        Promptfoo (OpenAI's named replacement) or your own harness

  Building custom eval pipeline?
    --> Roll your own with LLM-as-judge + the RAG Triad structure
```

</div>

### الگوی ارزیاب سفارشی (Custom Evaluator Pattern)

الگوی محوری برای یک ارزیاب سفارشی ساده است: به ازای هر یک از ابعاد سه‌گانه (Triad)، از فراخوانی‌های باینری داوری با مدل (LLM-as-judge) استفاده کنید و سپس نتایج را تجمیع (Aggregate) نمایید.

<div dir="ltr">

```python
# Pseudocode: Core faithfulness evaluator (other dimensions follow the same pattern)

def evaluate_faithfulness(answer: str, context: str, judge) -> float:
    # Step 1: Extract atomic claims from the answer
    claims = judge.generate(f"List every factual claim as a JSON array:\n{answer}")

    # Step 2: Verify each claim against context (binary YES/NO)
    supported = sum(
        1 for claim in json.loads(claims)
        if "YES" in judge.generate(
            f"Is this claim supported by the context? YES or NO.\n"
            f"Claim: {claim}\nContext: {context}"
        ).upper()
    )
    return supported / max(len(json.loads(claims)), 1)
```

</div>

همین الگوی تجزیه و سپس داوری (Decompose-then-judge) را برای ارتباط کانتکست (Context relevance به ازای هر Chunk: «آیا این بخش به پرس‌وجو مرتبط است؟») و ارتباط پاسخ (Answer relevance: تولید سوالات فرضی و اندازه‌گیری شباهت به پرس‌وجوی اصلی) نیز به کار ببرید.

---

<a id="system-design-interview-angle"></a>

## زاویه دید مصاحبه طراحی سیستم (System Design Interview Angle)

### سوال: شما یک سیستم RAG را مستقر (Deploy) کرده‌اید و کاربران گزارش می‌دهند که پاسخ‌ها گاهی اشتباه هستند. چگونه این مشکل را به طور سیستماتیک ریشه‌یابی، عیب‌یابی و برطرف می‌کنید؟

**پاسخ قوی:**

من از سه‌گانه RAG (RAG Triad) برای ایزوله‌سازی حالت شکست (Failure mode) استفاده می‌کنم:

۱. **نمونه‌گیری از پرس‌وجوهای ناموفق**: جمع‌آوری ۵۰ تا ۱۰۰ پرس‌وجو که کاربران در آن‌ها پاسخ‌های نادرست را نشانه‌گذاری کرده‌اند. سپس دسته‌بندی آن‌ها بر اساس نوع شکست.

۲. **اجرای سه‌گانه (Run the triad)**:
   - **ارتباط کانتکست (Context Relevance) پایین است؟** --> مشکل از بازیابی (Retrieval) است. سیستم اسناد اشتباهی را واکشی می‌کند. راه‌حل: بررسی امتیازهای شباهت Embedding، بررسی تطابق زبان پرس‌وجو با زبان اسناد، امتحان جستجوی ترکیبی یا هیبرید (BM25 + متراکم/Dense)، افزودن یک Reranker.
   - **مستند بودن (Groundedness) پایین است؟** --> مشکل از توهم (Hallucination) است. LLM با وجود داشتن کانتکست مناسب، از خود اطلاعات نادرست سرهم می‌کند. راه‌حل: تقویت System Prompt («تنها بر اساس کانتکست ارائه‌شده پاسخ بده»)، الزام به ارجاع به شناسه Chunkها (Chunk IDs) و راستی‌آزمایی آن‌ها، یا سوییچ به مدلی با توانایی پیروی بهتر از دستورالعمل‌ها. کاهش دما (Temperature) دیگر یک اهرم سراسری و تضمین‌شده نیست: مدل‌های GPT-6.2 و 6.3 هیچ پارامتر نمونه‌برداری (sampling parameters) نمی‌پذیرند و جدیدترین مدل‌های Claude نیز پارامترهای غیرپیش‌فرض را نمی‌پذیرند.
   - **ارتباط پاسخ (Answer Relevance) پایین است؟** --> سیستم محتوای مرتبط را بازیابی کرده و صادقانه خلاصه می‌کند، اما اصل سوال را از دست می‌دهد. راه‌حل: بهبود درک پرس‌وجو (بازنویسی پرس‌وجو، رویکرد HyDE)، افزودن دسته‌بندی پرس‌وجو برای هدایت (Route) به ایندکس صحیح.

۳. **ساخت تست رگرسیون**: ۵۰ پرس‌وجوی ناموفق را بردارید، پاسخ‌های مورد انتظار را برچسب‌گذاری (Annotate) کنید و آن‌ها را به مجموعه آزمون طلایی (Golden test set) بیفزایید. هر تغییر آتی در پایپ‌لاین باید از پس این موارد آزمون با موفقیت برآید.

۴. **راه‌اندازی مانیتورینگ مداوم**: نمونه‌گیری از ۵٪ ترافیک پروداکشن برای ارزیابی خودکار. ارسال هشدار زمانی که وفاداری (Faithfulness) به زیر 0.80 یا ارتباط کانتکست (Context relevance) به زیر 0.60 افت کند.

بینش کلیدی این است که «پاسخ‌ها اشتباه هستند» یک تشخیص ریشه‌ای نیست، بلکه صرفاً یک نشانه (علامت بیماری) است. سه‌گانه RAG یک شکایت مبهم را به یک علت ریشه‌ای مشخص و قابل اقدام تبدیل می‌کند.

### سوال: چگونه یک سیستم RAG را زمانی که پاسخ‌های حقیقت پایه (Ground-truth) در اختیار ندارید، ارزیابی می‌کنید؟

**پاسخ قوی:**

این رایج‌ترین سناریو در دنیای واقعی است. من از یک رویکرد سه‌لایه استفاده می‌کنم:

**لایه ۱: متریک‌های بی‌نیاز از مرجع (روز اول)**. متریک‌های وفاداری (Faithfulness) و ارتباط کانتکست (Context relevance) در RAGAS به هیچ حقیقت پایه‌ای (Ground truth) نیاز ندارند. آن‌ها به شما می‌گویند که آیا سیستم دچار توهم است و آیا بازیابی به درستی کار می‌کند یا خیر. شما می‌توانید بلافاصله این متریک‌ها را روی هر پرس‌وجویی اجرا کنید.

**لایه ۲: مجموعه طلایی داده‌های ساختگی (هفته اول)**. از TestsetGenerator در RAGAS برای ساخت جفت‌های ساختگی (پرس‌وجو، پاسخ) از روی پیکره متنی (Corpus) خود استفاده کنید. این کار حقیقت پایه‌ای تقریبی برای صحت پاسخ و بازیابی کانتکست (Context recall) در اختیارتان می‌گذارد. نمونه‌ای از آن‌ها را برای اعتبارسنجی کیفیت، به صورت انسانی بازبینی کنید.

**لایه ۳: مجموعه طلایی برگرفته از پروداکشن (ماه اول)**. لاگ‌های پروداکشن را برای پرس‌وجوهایی با رضایت بالای کاربران (لایک، عدم وجود سوالات تکمیلی/Follow-up) استخراج و کاوش کنید. از ارزیاب‌ها و برچسب‌گذاران انسانی بخواهید این موارد را با پاسخ‌های مرجع برچسب‌گذاری کنند. این کار یک مجموعه طلایی می‌سازد که الگوهای استفاده واقعی را منعکس می‌کند، نه توزیع‌های ساختگی و مصنوعی را.

بده‌بستان (Trade-off) اصلی در اینجا میان دقت در برابر سرعت است. لایه ۱ در عرض چند ساعت به شما سیگنال می‌دهد اما تقریبی است. لایه ۳ حقیقت پایه را در اختیارتان می‌گذارد اما هفته‌ها زمان می‌برد. هر سه لایه را به صورت موازی اجرا کنید و از لایه ۱ برای دریافت بازخورد فوری کار را آغاز نمایید.

### سوال: پایپ‌لاین ارزیابی RAG شما روزانه ۵۰۰ دلار هزینه فراخوانی‌های داوری LLM تولید می‌کند. چگونه این هزینه را کاهش می‌دهید؟

**پاسخ قوی:**

پنج استراتژی به ترتیب میزان اثرگذاری:

۱. **سطح‌بندی مدل‌های داور (Tiered judge models)**: از یک داور کوچک مانند GPT-6 Luna (حدود ۰.۰۰۱ دلار به ازای هر پرس‌وجو برای سه‌گانه کامل) پس از اطمینان از هم‌نظری آن با داور پیشرو روی مجموعه کالیبراسیون، برای نمونه‌گیری پروداکشن (۹۰٪ از حجم ترافیک) استفاده کنید. مدل‌های Claude Opus 5.5 (حدود ۰.۰۴ دلار به ازای هر پرس‌وجو) یا GPT-6.2 Sol (حدود ۰.۰۲ دلار به ازای هر پرس‌وجو) را برای تست‌های رگرسیون CI و وارسی‌های عمیق هفتگی رزرو کنید. با توجه به اختلاف قیمت ۲۰ تا ۴۰ برابری، همین اقدام به تنهایی هزینه‌ها را بیش از ۸۰٪ کاهش می‌دهد.

۲. **نمونه‌گیری هوشمند (Smart sampling)**: همه پرس‌وجوها را ارزیابی نکنید. ۵٪ از ترافیک پروداکشن را به صورت لایه‌بندی‌شده بر اساس نوع پرس‌وجو و بخش‌بندی کاربران نمونه‌گیری کنید. برای CI، تنها مجموعه طلایی (۵۰۰ پرس‌وجو) را اجرا کنید، نه کل مجموعه ساختگی را.

۳. **کش کردن (Caching)**: بسیاری از پرس‌وجوهای پروداکشن مشابه هستند. چندتایی (Tuple) شامل (پرس‌وجو، کانتکست، پاسخ) را هش (Hash) کرده و نتایج ارزیابی را کش کنید. ورودی‌های یکسان یا تقریباً یکسان امتیاز کش‌شده را دریافت می‌کنند.

۴. **پیش‌فیلترهای هیوریستیک (Heuristic pre-filters)**: پیش از فراخوانی داور LLM، بررسی‌های ارزان‌قیمت هیوریستیک را اجرا کنید. اگر پاسخ حاوی «نمی‌دانم» است یا همپوشانی صفر با کانتکست دارد (ROUGE-L < 0.1)، ارزیابی پرهزینه وفاداری (Faithfulness) را نادیده بگیرید و مستقیماً امتیاز را اختصاص دهید.

۵. **مدل‌های تصمیم‌گیری و پردازش دسته‌ای (Batch and decision models)**: اجراهای شبانه و هفتگی را به یک Batch API (با ۵۰٪ تخفیف) منتقل کنید، و راستی‌آزمایی باینری ادعاها را به یک داور مدل تصمیم‌گیری تایپ‌شده (Typed decision-model judge) مانند Decisions API شرکت OpenAI، مدل Gemini Decision 2 یا Jev بسپارید. این کار را به بررسی در برابر متن منبع محدود می‌کنم، زیرا این مدل‌ها وقتی باید صحت پاسخ را بدون کمک داوری کنند سهل‌گیر هستند. نباید انتظار داشت مدل تصمیم‌گیری دقت را افزایش دهد: پژوهش‌های سپتامبر ۲۰۲۶ نشان داد خطاهای بااطمینان آن غالباً با داوران LLM مشترک است؛ بنابراین آبشاری کردن فرآیند در هزینه‌ها صرفه‌جویی می‌کند، اما یک بخش برچسب‌گذاری‌شده توسط انسان همچنان معیار اصلی راستی‌آزمایی واقعی است.

هدف این است که بودجه ارزیابی را در جایی صرف کنید که بیشترین سیگنال را ارائه می‌دهد: روی موارد مبهم و لب مرزی که استدلال دقیق و ظریف داور LLM در آن‌ها اهمیت دارد، و روی برچسب‌های انسانی که هر داوری را در مسیر درست نگه می‌دارند.

---

<a id="references"></a>

## مراجع (References)

- Es et al. "RAGAS: Automated Evaluation of Retrieval Augmented Generation" (2023, arXiv:2309.15217)
- TruLens. "The RAG Triad" (2024)
- DeepEval. "Using the RAG Triad for RAG Evaluation" (2025)
- Confident AI. "RAG Evaluation Metrics" (2025)
- Microsoft. "The Path to a Golden Dataset" (2025)
- Prem AI. "RAG Evaluation: Metrics, Frameworks & Testing" (2026)
- Rao and Callison-Burch. "Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places" (arXiv 2609.29769, v3, October 2026)
- [مقاله «مدل‌های تصمیم‌گیری داوران سریع اما سهل‌گیری هستند» (arXiv 2612.12159، دسامبر ۲۰۲۶)](https://arxiv.org/abs/2612.12159)
- [مقاله AltRA-Test (arXiv 2611.26073، نوامبر ۲۰۲۶)](https://arxiv.org/abs/2611.26073)
- MTEB team. "RTEB: Retrieval Embedding Benchmark" (October 2025)
- Qdrant. "Qdrant-FineWeb-10B" (September 2026)
- مستندات RAGAS. "Testset Generation for RAG" (docs.ragas.io)

---

*قبلی: [RAG چندوجهی (Multi-Modal RAG)](12-multimodal-rag.md) | بعدی: [RAG در مقیاس پروداکشن (Production RAG at Scale)](14-production-rag-at-scale.md)*

</div>
