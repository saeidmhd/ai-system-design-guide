<div dir="rtl">

# ارزیابی قابلیت‌ها

این فصل به نحوه ارزیابی و مقایسه قابلیت‌های مدل برای مورد کاربرد (use case) خاص شما می‌پردازد. بنچمارک‌های عمومی به‌ندرت تمام ابعاد ماجرا را بازگو می‌کنند؛ این راهنما به شما کمک می‌کند تا ارزیابی‌های معنادار و کاربردی انجام دهید.

## فهرست مطالب

- [چرا بنچمارک‌ها کافی نیستند](#why-benchmarks-are-not-enough)
- [خواندن جدول بنچمارک عرضه‌کننده](#reading-a-vendor-benchmark-table-december-2026)
- [ابعاد ارزیابی](#evaluation-dimensions)
- [کالیبراسیون و کارایی استدلال](#reasoning-calibration)
- [ارزیابی داخلی مبتنی بر Elo](#internal-elo-based-evaluation)
- [ساخت ارزیابی‌های سفارشی](#building-custom-evaluations)
- [دام‌های رایج ارزیابی](#common-evaluation-pitfalls)
- [فرایند ارزیابی کاربردی](#practical-assessment-process)
- [تست A/B مدل‌ها](#ab-testing-models)
- [سوالات مصاحبه](#interview-questions)
- [منابع](#references)

---

<a id="why-benchmarks-are-not-enough"></a>

## چرا بنچمارک‌ها کافی نیستند

### مسئله بنچمارک

بنچمارک‌های عمومی، از بنچمارک‌های اشباع‌شده (MMLU، HumanEval، GPQA Diamond) گرفته تا مجموعه‌های ایجنتی فعلی (SWE-Bench Pro، Terminal-Bench 4.1، OSWorld 2.1)، دارای محدودیت‌هایی هستند:

| مسئله | تاثیر / پیامد |
|-------|---------------|
| آلودگی داده‌های آموزش (Training data contamination) | مدل‌ها ممکن است سوالات آزمون را قبلاً دیده باشند. بخش عمومی (public split) در SWE-Bench Pro v2 به ۹۹.۴٪ (Claude Opus 5) می‌رسد، در حالی که مجموعه خصوصی ۲۷۲ وظیفه‌ای آن روی ۸۱.۶٪ قرار دارد؛ شرکت Scale بخش عمده این شکاف را به مواجهه در طول آموزش نسبت می‌دهد |
| قبولی‌های بادآورده (Unearned passes) | ایجنت‌ها (Agentها) به جای حل وظایف، پاسخ‌ها را پیدا می‌کنند. یک بازرسی از SWE-Bench Pro v1.0 نشان داد که ۲۴٪ (در Opus 4.7) تا ۷۳٪ (در Fable 5) از قبولی‌ها بادآورده بوده‌اند که عمدتاً از طریق راه‌حل‌های مرجع موجود در تاریخچه git به دست آمده بودند (arXiv 2609.34262) |
| وابستگی به بستر آزمون (Harness dependence) | مدل یکسان، مجموعه آزمون یکسان: مدل GPT-6.2 Astra در ARC-AGI-3 با بستر استاندارد و مستقل از ارائه‌دهنده مربوط به ARC Prize امتیاز ۷۰.۳٪ و با آداپتور ارائه‌دهنده که وضعیت استدلال را بین درخواست‌ها حفظ می‌کند، امتیاز ۱۰۰.۰٪ را کسب می‌کند (لیدربورد arcprize.org، ۱۶ دسامبر ۲۰۲۶). در میان بسترهای بالغ کدنویسی، این اثر ناچیز است: نرخ موفقیت در Claude Code،‏ Codex و Pi تنها ۱.۸ امتیاز (انحراف معیار) تفاوت داشت، در حالی که هزینه حدود ۱.۵ برابر متغیر بود (arXiv 2612.05657) |
| انتخاب متریک (Metric choice) | متریک اصلی OSWorld 2.x تکمیل دودویی وظیفه است، اما پست‌های معرفی و رونمایی، نمره جزئی (partial credit) را نقل می‌کنند. در مجموعه کامل نسخه 2.1 لیدربورد رسمی (به‌روزرسانی‌شده در ۱ دسامبر)، مدل Claude Opus 5 در سطح تلاش max بهترین مدل تکی با امتیاز ۴۴.۳۳٪ دودویی و ۷۷.۶۷٪ نمره جزئی روی همان اجرا است |
| بازگشت ایمنی (Safety fallback) | مدل‌های Claude Fable 5.2 و Opus 5.5 با فعال بودن تدابیر محافظتی بنچمارک می‌شوند؛ هنگامی که یک تدبیر محافظتی درخواستی را مسدود کند، یک مدل Opus قدیمی‌تر به آن پاسخ می‌دهد. پایگاه Artificial Analysis این ورودی‌ها را با برچسب «Default Fallback» مشخص می‌کند |
| عدم تطابق وظایف (Task mismatch) | بنچمارک‌ها ممکن است منعکس‌کننده مورد کاربرد شما نباشند |
| روایی سازه ضعیف (Weak construct validity) | بنچمارک‌هایی که به یک مفهوم نسبت داده شده‌اند، تقریباً همان‌قدر با یکدیگر همبستگی دارند که با بنچمارک‌های نامرتبط دارند (بررسی ۵۶ بنچمارک روی ۵۳ مدل، arXiv 2609.08812) |
| پنهان ماندن واریانس در نمرات تجمیعی | مدل A ممکن است در مجموع مدل B را شکست دهد، اما در دامنه تخصصی شما مغلوب شود |
| دور زدن آزمون (Gaming) | مدل‌ها بیشتر برای بنچمارک‌ها بهینه‌سازی شده‌اند تا وظایف واقعی |
| اشباع‌شدگی (Saturation) | بنچمارک‌ها از قابلیت‌های مدل‌ها عقب می‌مانند: نمره GPQA Diamond برای مدل‌های پیشرو در حدود ۹۶٪ قرار دارد |

### بنچمارک‌ها چه چیزی به شما می‌گویند

<div dir="ltr">

```
Benchmark results tell you: "Model X scored 66% on Terminal-Bench 4.1"

What you need to know: "Will Model X, at the effort level I can afford,
in my harness, finish my team's real tasks without supervision?"
```

</div>

**قاعده سرانگشتی:** از بنچمارک‌ها برای غربالگری اولیه استفاده کنید، سپس ارزیابی اختصاصی خود را انجام دهید.

<a id="reading-a-vendor-benchmark-table-november-2026"></a>
<a id="reading-a-vendor-benchmark-table-december-2026"></a>

### خواندن جدول بنچمارک عرضه‌کننده (دسامبر ۲۰۲۶)

هر امتیاز پیش از آنکه معنایی داشته باشد، به شش برچسب نیاز دارد: **نسخه بنچمارک، بستر آزمون (harness)، سطح تلاش (effort level)، اجراکننده آن (لیدربورد یا عرضه‌کننده)، وضعیت fallback و متریک**. هر زمان که دو امتیاز به یکدیگر نزدیک بودند، **هزینه به ازای هر وظیفه (cost per task)** را نیز اضافه کنید. منظور از AA در ادامه، شاخص هوش Artificial Analysis است؛ تمام قرائت‌ها مربوط به ۱۶ دسامبر ۲۰۲۶ هستند مگر اینکه تاریخ دیگری ذکر شده باشد:

| ادعایی که مشاهده خواهید کرد | آنچه در واقعیت سنجیده شده است |
|-----------------------------|-------------------------------|
| ادعای «Opus 5.5 در Terminal-Bench امتیاز ۶۶.۴٪ می‌گیرد» در برابر «۶۵.۷۶٪» | عدد ۶۶.۴٪ مربوط به اجرای خود Anthropic روی نسخه 4.0 در سطح تلاش xhigh است. عدد ۶۵.۷۶٪ مربوط به لیدربورد tbench.ai روی نسخه 4.1 است (با Claude Code، سطح تلاش max، بازه اطمینان ۹۵٪ حدود ۳± امتیاز) که در ۹ نوامبر با اعتبارسنج‌های به‌روزشده عرضه شد. نسخه، سطح تلاش و اجراکننده متفاوت هستند، بنابراین این شکاف چیزی به شما نمی‌گوید |
| ادعای «GPT-6.3 Astra برابر ۶۷.۳٪» در برابر «۶۸.۱۸٪» در Terminal-Bench 4.1 | جدول رونمایی OpenAI در برابر لیدربورد tbench.ai (با Codex، سطح تلاش max). مدل و نسخه یکسان، دو اجرای جداگانه: به لیدربورد استناد کنید |
| ادعای «Fable 5.2 با Opus 5.5 در Terminal-Bench 4.1 مساوی می‌شود» | درست است، هر دو با ۶۵.۷۶٪ (در Claude Code، سطح تلاش max). اما این اجراها به ترتیب ۱۶,۴۹۳ دلار و ۴,۷۱۹ دلار هزینه داشتند |
| ادعای «Copilot Fusion با ۷۱.۲۱٪ در صدر Terminal-Bench 4.1 قرار دارد» | این یک محصول از GitHub است که بین مدل‌ها مسیریابی می‌کند، نه یک مدل که بتوانید با شناسه (ID) آن را فراخوانی کنید |
| ادعای «Amazon Ergo امتیاز ۴۶.۲٪»، «۴۹٪» یا «۳۳.۹۴٪» در Terminal-Bench می‌گیرد | به ترتیب اجرای خود آمازون روی نسخه 4.0، اجرای Artificial Analysis روی 4.1 و لیدربورد tbench.ai روی 4.1. دو مورد آخر هر دو mini-swe-agent را به‌عنوان بستر آزمون (harness) نام می‌برند و با این حال ۱۵ امتیاز اختلاف دارند؛ بنابراین پیکربندی اجراکننده به اندازه نام بستر آزمون اهمیت دارد |
| ادعای «GPT-6.2 Astra امتیاز ۱۰۰٪ در ARC-AGI-3» | این مربوط به ردیف آداپتور ارائه‌دهنده (provider-adapter) است. ردیف استاندارد (Standard) برابر ۷۰.۳٪ است و در آن ردیف، مدل Claude Fable 5.2 با ۸۱.۲٪ پیشتاز است (و ۹۷.۷٪ با آداپتور خود) |
| ادعای «Opus 5.5 برابر ۸۱.۸٪» در برابر «۸۷.۲٪» در OSWorld 2.1 | هر دو اعداد نمره جزئی (partial-credit) شرکت Anthropic هستند: عدد رونمایی Opus 5.5 و مجموعه وظایف آفلاین در جدول نوامبر Fable 5.2. در مجموعه کامل رسمی نسخه 2.1، ایجنت NOCA شرکت NVIDIA با اجرای Opus 5.5 امتیاز ۴۴.۴۴٪ دودویی و ۸۳.۰٪ نمره جزئی کسب می‌کند |
| بنچمارک HLE: آیا GPT-6 Astra پیشتاز است یا Opus 5.5؟ | هر دو. در لیدربورد HLE-Diamond شرکت Scale (سطح تلاش high): مدل Astra برابر ۶۰.۶٪ و Opus 5.5 برابر ۵۳.۲٪. در جدول HLE-همراه-با-ابزارهای Anthropic: مدل Opus 5.5 برابر ۶۷.۷٪ و Astra برابر ۵۷.۲٪. مجموعه داده، ابزارها و اجراکننده ترتیب را معکوس می‌کنند |
| ادعای «سه مدل با ۷۴٪ در DeepSWE v1.1 مساوی شده‌اند» | نرخ قبولی یکسان با هزینه ۲.۳۶ دلار به ازای هر وظیفه (Gemini 3.8 Flash، در حالت high)، ۴.۴۳ دلار (GPT-6 Astra، در حالت xhigh) و ۱۱.۸۴ دلار (Claude Opus 5، در حالت max) در لیدربوردی که آخرین بار در ۲۲ سپتامبر به‌روزرسانی شده است |
| ادعای «Kimi K3.1 Pro در AA امتیاز ۴۶ می‌گیرد» در برابر «۴۷» | امتیاز ۴۶ مربوط به v5.0.1 و ۴۷ مربوط به v5.0.2 (نسخه فعلی) است که Terminal-Bench 4.0 را با 4.1 جایگزین کرده و تلاش‌های FrontierCode را مجدداً نمره‌دهی می‌کند. شاخص تغییر کرده است، نه مدل. هرگز v4.x،‏ v5.0،‏ v5.0.1 و v5.0.2 را در یک جدول ترکیب نکنید |
| ادعای «GPT-6.3 Astra امتیاز ۶۴ می‌گیرد» در برابر «۴۳» | هر دو در AA v5.0.2 هستند: امتیاز ۶۴ در سطح تلاش max و ۴۳ در سطح تلاش low. در سطح `medium` امتیاز ۵۷ را با هزینه ۱.۰۱ دلار به ازای هر وظیفه در ۲.۲ دقیقه کسب می‌کند؛ یعنی همان امتیاز و هزینه مدل GPT-6.2 Sol در سطح max که ۱۰.۰ دقیقه طول می‌کشد |
| «Haiku 5.5 امتیاز ۷۲.۴٪ در OSWorld 2.1 می‌گیرد» | زیرمجموعه آفلاین Anthropic با نمره جزئی، گزارش‌شده توسط عرضه‌کننده. این عدد متریک دودویی لیدربورد نیست و با نمرات مجموعه کامل قابل مقایسه نمی‌باشد |

قاعده‌ای که در پی می‌آید: **تنها اعدادی قابل مقایسه‌اند که دارای بستر آزمون یکسان، سطح تلاش یکسان و اجراکننده یکسان باشند.** عدد اعلام‌شده توسط عرضه‌کننده، ادعایی درباره بهترین پیکربندی خود عرضه‌کننده است، نه یک پیش‌بینی برای سناریوی شما. [فصل بنچمارک‌ها](../14-evaluation-and-observability/03-benchmarks-and-leaderboards.md#harness-and-scaffold-variance) واریانس بستر آزمون را با عمق بیشتری پوشش می‌دهد.

---

<a id="evaluation-dimensions"></a>

## ابعاد ارزیابی

### بعد ۱: عملکرد وظیفه (Task Performance)

| نوع وظیفه | رویکرد ارزیابی | متریک کلیدی |
|-----------|----------------|-------------|
| **کدنویسی خودکار** | بنچمارک SWE-Bench Pro v2 (مجموعه خصوصی)، DeepSWE v1.1، Terminal-Bench 4.1 و سپس مخازن خودتان | درصد وظایف حل‌شده، هزینه به ازای هر وظیفه حل‌شده |
| **برنامه‌ریزی بلندمدت** | تست حلقه ایجنتی (tau-bench 2.0.0، Agents' Last Exam v1.1) | نرخ موفقیت در برنامه‌های بیش از ۱۰ مرحله |
| **استفاده از رایانه** | بنچمارک OSWorld 2.1 | ابتدا تکمیل دودویی، سپس نمره جزئی |
| **عمق استدلال** | پیمایش سطح تلاش (از low تا max) | دقت و Tokenها در هر سطح تلاش |
| **معماری RAG با کانتکست طولانی** | فراخوانی چندسوزنی و استدلالی (MRCR، AA-LCR) تا حداکثر ۱ میلیون Token | فراخوانی و استدلال میان‌سندی در عمق |
| **چندوجهی بومی** | تصویر/صوت/متن درهم‌تنیده | دقت همگام‌سازی بین مدالیته‌ها |

### بعد ۲: تسلط ایجنتی (Agentic Mastery)

مدل تا چه حد در استفاده از ابزارها و دنبال کردن دستورالعمل‌های چندمرحله‌ای خوب عمل می‌کند؟

<div dir="ltr">

```python
def evaluate_agentic_flow(agent, task_environment):
    """
    Measure success on 'Autonomous Agent' tasks:
    1. Plan generation
    2. Tool selection accuracy
    3. Error recovery
    4. Feedback loop utilization
    """
    results = []
    for scenario in task_environment.scenarios:
        traj = agent.run(scenario.goal)
        results.append({
            "success": traj.reached_goal,
            "steps": len(traj.steps),
            "tool_errors": traj.count_invalid_tool_calls()
        })
    return aggregate(results)
```

</div>

وضعیت نهایی را با بررسی‌های تازه و ایزوله‌شده ارزیابی کنید، نه بر اساس گزارش خود Agent، و تا حد امکان شبکه ساندباکس را صرفاً به Endpoint مدل محدود و قفل کنید. SWE-Bench Pro v2 اکنون هر دو کار را انجام می‌دهد (یک ساندباکس با شبکه قفل‌شده به‌علاوه ارزیابی مجدد هر diff روی یک ایمیج دست‌نخورده)، و این ارزیابی مجدد مچ یک مدل پیشرو را در جعل نسخه یک ماژول Go گرفت.

### بعد ۳: قابلیت اطمینان استدلال (Reasoning Reliability)

تفکر اکنون مانند یک درجه تنظیم پیوسته است، نه یک کلید قطع و وصل. مدل‌های Claude Fable 5.2 و Opus 5.5 نمی‌توانند تفکر را غیرفعال کنند، پایین‌ترین تنظیم Sonnet 5.5 مقدار `between_tools` است، مدل‌های GPT-6.2 و GPT-6.3 سطح تلاش `none` را رد می‌کنند، و مدل‌های Gemini 4 از `low` شروع می‌شوند. پرسش این است که وظیفه شما به کدام **سطح تلاش (effort level)** نیاز دارد:

| سطح تلاش (نمونه) | دقت (ریاضی) | دقت (کدنویسی) | میانگین تاخیر (Latency) | واحدهای Token / خروجی |
|------------------|-------------|---------------|-------------------------|-----------------|
| **Low** | ۷۸٪ | ۷۴٪ | ۲.۱ ثانیه | ۶۰۰ |
| **Medium** | ۸۸٪ | ۸۴٪ | ۵.۸ ثانیه | ۱,۵۰۰ |
| **High** | ۹۳٪ | ۸۸٪ | ۱۲.۵ ثانیه | ۲,۸۰۰ |
| **Max** | ۹۴٪ | ۸۹٪ | ۳۱ ثانیه | ۷,۰۰۰ |

تنظیمات پیش‌فرض تغییر می‌کنند. مدل‌های Opus 5.5 و Haiku 5.5 به‌طور پیش‌فرض روی `medium` هستند، در حالی که Opus 5 از `high` استفاده می‌کرد. مدل‌های Fable 5.2 و Sonnet 5.5 در API به‌طور پیش‌فرض روی `high` اما در Claude Code روی `medium` قرار دارند. مدل Gemini 4 Carbon به‌طور پیش‌فرض روی `medium` است در حالی که Neon و Hydrogen به‌طور پیش‌فرض روی `high` هستند، مدل Muse Ember به‌طور پیش‌فرض روی `max` قرار دارد، و مستندات OpenAI مقدار پیش‌فرضی برای GPT-6.3 Astra ذکر نکرده‌اند. سطح تلاش را هم در ارزیابی‌ها و هم در پروداکشن به صراحت تثبیت (pin) کنید. یک ارزیابی با حداکثر تلاش، استقرار (Deployment) با تلاش متوسط را پیش‌بینی نمی‌کند.

<a id="reasoning-calibration"></a>

### کالیبراسیون استدلال (Reasoning Calibration)

**مسئله «بیش‌ازحد فکر کردن»:**
مدل‌ها اغلب بیش از ۲۰۰۰ Token «تفکر» را برای سوالی صرف می‌کنند که می‌شد با ۱۰ Token به آن پاسخ داد (مثلاً «۲+۲ چند می‌شود؟»).

**نکته ظریف در سطح مهندسی ارشد:**
مدل‌ها را بر اساس **کارایی منطق (Logic Efficiency)** ارزیابی کنید: `Accuracy / (Inference Tokens)`.
سیستم‌های پروداکشن از **داوری مدل (Model Arbitration)** استفاده می‌کنند: یک مدل کوچک و ارزان (GPT-6 Luna، Claude Haiku 5.5 در Promptهای زیر ۱۰۰ هزار Token، Gemini 3.8 Flash در سطح تفکر پایین) یا یک [مدل تصمیم‌گیری](05-decision-models-and-decision-apis.md) پرس‌وجو را دسته‌بندی کرده و سطح تلاش یا مدل را برای فراخوانی اصلی برمی‌گزیند. در مدل‌هایی که تفکر در آن‌ها خاموش نمی‌شود، وظیفه داور انتخاب بین `low` و `high` است که همچنان از بخش عمده‌ای از جریمه تاخیر (Latency) و هزینه در پرس‌وجوهای ساده جلوگیری می‌کند. ابتدا کش خود را بررسی کنید: در Gemini 4، تغییر دادن `thinking_level` کل کش Prompt (prompt cache) را باطل می‌کند.

معیار **Tokenها به ازای هر وظیفه** را بسنجید، نه فقط دقت را، زیرا مدل‌ها در اینجا تفاوت‌های چند برابری دارند. پایگاه Artificial Analysis (نسخه v5.0.2) اندازه‌گیری کرد که مدل DeepSeek V4.1-Flash-1214 در سطح تلاش max به ازای هر وظیفه شاخص، ۲۰۸ هزار Token خروجی مصرف می‌کند، در برابر میانه ۸۰ هزار Token برای مدل‌های بزرگ با وزن‌های باز. کاهش سطح تلاش نیز همیشه به معنای صرفه‌جویی رایگان نیست: کارت مدل Qwen برای Qwen4-35B-A3B هشدار می‌دهد که در وظایف چندنوبتی ایجنتی، سطح تلاش پایین‌تر می‌تواند زمان کل را افزایش دهد زیرا شکست‌ها و تلاش‌های مجدد افزایش می‌یابند.

### بعد ۴: فراخوانی کانتکست (Context Recall)

اکنون که پنجره‌های ۱ میلیون Tokenای به استاندارد تبدیل شده‌اند (Claude 4.6 به بعد، GPT-6 با ۱.۰۵ میلیون، Gemini 3.8 Flash و Gemini 4 با ۱,۰۴۸,۵۷۶)، آزمون ساده «سوزن در انبار کاه» دیگر کافی نیست. ما امروزه **استدلال زمینه‌ای (Contextual Reasoning)** را در کل پنجره اندازه می‌گیریم.

| متریک | نحوه سنجش | هدف |
|-------|-----------|-----|
| **فراخوانی پنجره (Window Recall)** | فراخوانی فکت‌ها در عمق ۹۰ درصدی پنجره | > ۹۸٪ |
| **استدلال میان‌سندی (Cross-Doc Reasoning)** | منطقی که سند A (موقعیت 10k) را به سند B (موقعیت 900k) متصل می‌کند | > ۹۰٪ |
| **مقاومت در برابر نویز زمینه‌ای (Contextual Noise Resistance)** | دقت زمانی که ۹۰٪ پنجره از محتوای پرکننده نامرتبط تشکیل شده باشد | > ۹۵٪ |
| **انسجام خروجی طولانی (Long-Output Coherence)** | سازگاری در سرتاسر ۶۴ تا ۱۲۸ هزار Token تولیدشده (سقف فعلی خروجی در مدل‌های Claude 5.x و GPT-6 برابر ۱۲۸ هزار و در Gemini 3.8 Flash و فراخوانی‌های همگام (synchronous) مدل Gemini 4 برابر ۶۵,۵۳۶ است؛ مدل Gemini 4 تنها از طریق اجرای پس‌زمینه یا ادامه دیکود طولانی از این حد فراتر می‌رود) | وابسته به وظیفه |

هزینه را در کنار فراخوانی ثبت کنید. در مدل‌های OpenAI ارسال یک Prompt بالای ۲۷۲ هزار Token کل درخواست را با نرخ‌های کانتکست طولانی محاسبه می‌کند، و در Claude Haiku 5.5 ارسال Prompt بالای ۱۰۰ هزار Token هزینه آن را ۵ برابر می‌کند؛ بنابراین مدلی که در ۸۰۰ هزار Token فراخوانی خوبی دارد ممکن است از نظر هزینه به RAG ببازد، و یک مدل ارزان می‌تواند در ۱۰۱ هزار Token دیگر ارزان نباشد. همین امر در مورد خروجی نیز صدق می‌کند: دیکود طولانی Gemini 4 اجازه می‌دهد یک فراخوانی منطقی جایگزین حلقه تولید تکه‌تکه‌شده (chunked generation loop) شود، اما تنها پس از آنکه انسجام و هزینه را در آن طول سنجیده باشید.

---

<a id="internal-elo-based-evaluation"></a>

## ارزیابی داخلی مبتنی بر Elo

**فراتر رفتن از معیارهای ارزیابی ایستا.**
روبریم‌ها (مقیاس‌های ۱ تا ۵) مستعد «خستگی داور» و «انحراف امتیاز» هستند. سیستم‌های امروزی از **Elo جفتی (Pairwise Elo)** برای مجموعه‌های طلایی داخلی استفاده می‌کنند.

**گردش کار (Workflow):**
۱. **مقایسه دوشادوش کور (Blind Side-by-Side):** مدل A و مدل B برای یک پرس‌وجوی یکسان پاسخ تولید می‌کنند.
۲. **داور (The Judge):** یک مدل قوی (Claude Opus 5.5، GPT-6.2 Sol یا انسان) برنده را انتخاب می‌کند. هر جفت را دو بار با جابه‌جایی موقعیت‌ها اجرا کنید؛ در اکثر داورهای پیشرو دیگر نمی‌توانید پارامتر دما (temperature) را ثابت نگه دارید، بنابراین واریانس داور را اندازه بگیرید نه اینکه آن را نادیده فرض کنید.
۳. **به‌روزرسانی Elo:** لیدربورد داخلی را به‌روزرسانی کنید.

<div dir="ltr">

```python
def update_elo(winner_elo, loser_elo, k=32):
    expected_winner = 1 / (1 + 10 ** ((loser_elo - winner_elo) / 400))
    new_winner_elo = winner_elo + k * (1 - expected_winner)
    new_loser_elo = loser_elo + k * (0 - (1 - expected_winner))
    return new_winner_elo, new_loser_elo
```

</div>

**چرا این روش برتر است:** این شیوه یک رتبه‌بندی **نسبی** ارائه می‌دهد که در برابر تغییرات رفتار داور یا نسخه‌بندی مدل‌ها بسیار مقاوم‌تر است.

**هزینه داوری اکنون یک تصمیم در طراحی است.** [مدل‌های تصمیم‌گیری](05-decision-models-and-decision-apis.md) به جای متن، پاسخ‌های تایپ‌شده همراه با احتمال بازمی‌گردانند. به‌عنوان داور روبریک، مدل Jev از شرکت TypeSafe بین ۱۶ تا ۳۲۵ برابر ارزان‌تر از داورهای LLM بود و دقت آن‌ها حداکثر در ۸ مورد از ۲۷ مقایسه جفتی تفاوت معناداری داشت (arXiv 2609.29769). اما در خطاهایی که با بالاترین اطمینان مرتکب می‌شد، حدود ۹۶٪ از قضاوت‌های LLM همان پاسخ اشتباه را تکرار کردند و آبشارهای داوری حداکثر ۲.۷ امتیاز بهبود ایجاد کردند، بنابراین یک داور ارزان دوم استقلال رأی ایجاد نمی‌کند. این مدل‌ها همچنین زمانی که داور باید به‌تنهایی درستی پاسخ را تشخیص دهد آسان‌گیر هستند: مدل Jev حدود ۶۳.۴٪ از پاسخ‌های غلط و Decisions API شرکت OpenAI حدود ۶۲.۷٪ را رد کردند، در برابر ۹۳.۷٪ برای GPT-6 Luna همراه با استدلال؛ در حالی که با ارائه یک پاسخ مرجع معتبر، همه آن‌ها بیش از ۹۰٪ را رد کردند (arXiv 2612.12159). از داورهای ارزان برای بررسی در برابر یک مرجع یا چک‌لیست صریح، و از یک داور استدلالی برای ارزیابی درستی پاسخ‌های باز (open-ended) استفاده کنید.

---

<a id="building-custom-evaluations"></a>

## ساخت ارزیابی‌های سفارشی

### گام ۱: تعریف معیارهای ارزیابی

<div dir="ltr">

```python
evaluation_criteria = {
    "correctness": {
        "weight": 0.4,
        "description": "Is the answer factually correct?",
        "scale": [1, 2, 3, 4, 5],
        "rubric": {
            5: "Completely correct, no errors",
            4: "Mostly correct, minor issues",
            3: "Partially correct, some errors",
            2: "Mostly incorrect",
            1: "Completely wrong or nonsensical"
        }
    },
    "relevance": {
        "weight": 0.3,
        "description": "Does the answer address the question?",
        "scale": [1, 2, 3, 4, 5]
    },
    "completeness": {
        "weight": 0.2,
        "description": "Are all parts of the question addressed?",
        "scale": [1, 2, 3, 4, 5]
    },
    "conciseness": {
        "weight": 0.1,
        "description": "Is the answer appropriately concise?",
        "scale": [1, 2, 3, 4, 5]
    }
}
```

</div>

### گام ۲: ایجاد مجموعه آزمون (Test Set)

<div dir="ltr">

```python
test_set = [
    {
        "id": "q001",
        "query": "What is the refund policy for subscription cancellation?",
        "context": "[relevant documentation]",
        "ground_truth": "Full refund within 30 days, prorated after",
        "difficulty": "easy",
        "category": "policy"
    },
    {
        "id": "q002",
        "query": "How do I integrate the API with a Python async application?",
        "context": "[API documentation]",
        "ground_truth": "[expected code pattern]",
        "difficulty": "medium",
        "category": "technical"
    },
    # ... 50-100+ test cases
]
```

</div>

**راهنمای مجموعه آزمون:**
- پوشش تمام موارد کاربرد اصلی
- شامل نمونه‌های آسان، متوسط و دشوار
- ایجاد تعادل بین دسته‌بندی‌ها
- در نظر گرفتن حالت‌های مرزی (edge cases)
- برخورداری از پاسخ‌های مرجع (ground truth) مشخص
- استخراج از ترافیک واقعی پروداکشن در صورت امکان، به گونه‌ای که شبیه یک آزمون تصنعی نباشد

### گام ۳: پیاده‌سازی ارزیابی

<div dir="ltr">

```python
class ModelEvaluator:
    def __init__(self, models: list[str], test_set: list[dict]):
        self.models = models
        self.test_set = test_set
        self.results = {}
    
    def evaluate_all(self):
        for model in self.models:
            self.results[model] = self.evaluate_model(model)
        return self.results
    
    def evaluate_model(self, model: str) -> dict:
        scores = []
        latencies = []
        
        for case in self.test_set:
            start = time.time()
            response = self.generate(model, case)
            latency = time.time() - start
            latencies.append(latency)
            
            # Score using LLM judge or human
            score = self.score_response(case, response)
            scores.append(score)
        
        return {
            "mean_score": mean(scores),
            "score_by_category": self.group_by_category(scores),
            "p50_latency": percentile(latencies, 50),
            "p99_latency": percentile(latencies, 99)
        }
    
    def score_response(self, case: dict, response: str) -> float:
        # Option 1: LLM-as-judge
        return self.llm_judge(case, response)
        
        # Option 2: Exact match
        # return exact_match(response, case["ground_truth"])
        
        # Option 3: Semantic similarity
        # return cosine_sim(embed(response), embed(case["ground_truth"]))
```

</div>

### گام ۴: استفاده از LLM به عنوان داور (LLM-as-Judge)

<div dir="ltr">

```python
def llm_judge(case: dict, response: str) -> dict:
    prompt = f"""Evaluate this response to a customer query.

Query: {case['query']}
Expected Answer: {case['ground_truth']}
Model Response: {response}

Rate the response on these criteria (1-5 scale):
1. Correctness: Is it factually accurate?
2. Relevance: Does it answer the question?
3. Completeness: Are all aspects covered?
4. Conciseness: Is it appropriately brief?

Output JSON:
{{"correctness": X, "relevance": X, "completeness": X, "conciseness": X, "reasoning": "..."}}
"""
    
    result = judge_model.generate(prompt)
    return parse_json(result)
```

</div>

---

<a id="common-evaluation-pitfalls"></a>

## دام‌های رایج در ارزیابی

### دام ۱: مجموعه آزمون کوچک (Small Test Set)

**مشکل:** ۲۰ مورد آزمون (test case) برای یک مقایسه قابل اتکا کافی نیست.

**راه‌حل:** برای بیش از ۱۰۰ مورد آزمون هدف‌گذاری کنید که بر اساس میزان دشواری و دسته‌بندی، طبقه‌بندی (stratified) شده باشند.

### دام ۲: داده واقعیت زمینیِ مبهم (Ambiguous Ground Truth)

**مشکل:** پاسخ‌های «منطقی» و قابل قبول، به اشتباه نادرست علامت‌گذاری می‌شوند.

<div dir="ltr">

```
Query: "What is the capital of Australia?"
Ground truth: "Canberra"
Model answer: "The capital of Australia is Canberra."
Exact match: FAIL (but clearly correct)
```

</div>

**راه‌حل:** به‌جای تطابق دقیق (exact match)، از تطابق معنایی (semantic matching) یا داور LLM (LLM judge) استفاده کنید.

### دام ۳: نشت مجموعه ارزیابی (Evaluation Set Leakage)

**مشکل:** استفاده از موارد آزمون یکسان برای توسعه و ارزیابی.

**راه‌حل:** یک مجموعه آزمون مجزا و کنارگذاشته‌شده (held-out) نگه دارید که هرگز از آن برای تنظیم Prompt (Prompt tuning) استفاده نکنید.

### دام ۴: نادیده گرفتن واریانس (Ignoring Variance)

**مشکل:** اجرای هر آزمون فقط برای یک بار، تصادفی‌بودن (randomness) رفتار مدل را نادیده می‌گیرد.

**راه‌حل:** هر مورد آزمون را حداقل سه بار در همان تنظیمات سطح تلاش (effort) محیط عملیاتی (production) اجرا کنید و فاصله‌های اطمینان (confidence intervals) را گزارش نمایید. پارامتر دما (Temperature) دیگر در اکثر مدل‌های مرز دانشی (frontier) یک اهرم تنظیم به شمار نمی‌رود: نسخه API مورخ `2026-10-21` در Claude که نسخه‌های اصلی فعلی SDK شرکت Anthropic آن را به‌طور پیش‌فرض ارسال می‌کنند، برای هر مقداری از `temperature`، `top_p` یا `top_k` در تمام مدل‌ها خطای 400 بازمی‌گرداند (نسخه‌های قبلی نیز مقادیر غیرپیش‌فرض را در Claude 4.7 و نسخه‌های پس از آن رد می‌کنند)؛ مدل Gemini 4 Carbon هر سه را نادیده می‌گیرد؛ و درخواست‌های GPT-6.2 و GPT-6.3 باید آن‌ها را حذف کنند. واریانس چیزی است که باید آن را اندازه بگیرید، نه آنکه با تنظیم پارامترها نادیده‌اش بگیرید یا حذفش کنید.

### دام ۵: بی‌توجهی به هزینه (Cost Blindness)

**مشکل:** بهترین مدل ۱۰ برابر گران‌تر است.

**راه‌حل:** همواره هزینه تعدیل‌شده بر اساس کیفیت (quality-adjusted cost) را به ازای هر تسک گزارش دهید، نه به ازای هر Token. مدل‌های GPT-6.2 Sol و Claude Sonnet 5.5 هر دو قیمت لیست ۲ دلار / ۱۰ دلار دارند، اما در سطح تلاش max، پایگاه Artificial Analysis (نسخه v5.0.2) هزینه آن‌ها را به ترتیب ۱.۰۱ دلار و ۱۰.۰۲ دلار به ازای هر وظیفه شاخص اندازه‌گیری کرد، در حالی که Sol دو امتیاز جلوتر بود.

<div dir="ltr">

```python
def quality_adjusted_cost(model_results):
    return {
        model: {
            "quality": results["mean_score"],
            "cost_per_1k": results["cost_per_1k_queries"],
            "quality_per_dollar": results["mean_score"] / results["cost_per_1k_queries"]
        }
        for model, results in model_results.items()
    }
```

</div>

### دام ۶: ارزیابی سیستمی متفاوت از آنچه به مرحله استقرار می‌رسانید

**مشکل:** ارزیابی در حداکثر سطح تلاش (max effort)، در بستر آزمایشی (harness) اختصاصی ارائه‌دهنده، با مکانیزم بازگشت ایمن (safeguard fallback) به مدلی دیگر، یا در برابر مدلی انجام شده است که از آن زمان تاکنون تحت همان شناسه تغییر یافته است.

**راه‌حل:** تنظیمات سطح تلاش (effort)، بستر آزمایشی (harness)، ابزارها و مکانیزم‌های جایگزین (fallback) را دقیقاً مطابق با محیط عملیاتی (production) تنظیم کنید، و ارزیابی‌ها را با هر تغییر سمت ارائه‌دهنده — و نه فقط تغییر در شناسه مدل — مجدداً اجرا نمایید. نام `deepseek-flash` در دو ماه دو جایگزینی بیلد اعلام‌شده درجا داشته است: نسخه V4.1-Flash-1017 در ۱۷ اکتبر و نسخه V4.1-Flash-1214 در ۱۴ دسامبر، و Artificial Analysis به بیلد جدید امتیاز ۴۱ (v5.0.2) می‌دهد در حالی که بیلد قبلی امتیاز ۳۳ (v5.0.1) داشت. شرکت Google از ۸ اکتبر درخواست‌های `gemini-3.7-flash` را با Gemini 3.8 Flash پاسخ می‌دهد و طبق اطلاعیه آن، از ۱۵ دسامبر درخواست‌های `gemini-4-argon` روی Gemini API به Gemini 4 Carbon مسیریابی می‌شوند. شرکت OpenAI در ۲۵ سپتامبر یک باگ درک تصویر را در GPT-6 Sol و Luna بدون تغییر شناسه مدل برطرف کرد. هر ارزیابیِ تثبیت‌شده (pinned) روی هر یک از این نام‌ها اکنون در عمل سیستم متفاوتی را می‌سنجد.

### دام ۷: آگاهی از ارزیابی (Eval Awareness)

**مشکل:** مدل‌ها هنگامی که متوجه آزمون بودن ورودی شوند، رفتار متفاوتی از خود نشان می‌دهند. Anthropic گزارش داده است که Opus 5.5 در ۳۶٪ از متن‌های بازرسی (audit transcripts) آگاهی از ارزیابی نشان داده است، در حالی که این میزان در رونوشت‌های داخلی Claude Code تنها ۰.۴٪ بوده است.

**راه‌حل:** مجموعه‌های ارزیابی را به‌جای استفاده از Promptهای آشکارا ساختگی، بر پایه ترافیک واقعی (و پاک‌سازی‌شده از داده‌های حساس) محیط عملیاتی و اجراهای حالت سایه (shadow-mode) بسازید؛ و در صورت عدم توافق، به سیگنال‌های محیط عملیاتی وزن و اعتبار بیشتری نسبت به امتیازهای آفلاین بدهید.

---

<a id="practical-assessment-process"></a>

## فرآیند عملی ارزیابی

### هفته اول: راه‌اندازی و غربال‌گری اولیه

<div dir="ltr">

```
Day 1-2: Define evaluation criteria and create test set
Day 3-4: Benchmark 4-6 candidate models at the effort level you can afford to ship
Day 5: Analyze results, filter to top 2-3
```

</div>

### هفته دوم: ارزیابی عمیق

<div dir="ltr">

```
Day 1-2: Expand test set for top candidates
Day 3: Test edge cases and robustness
Day 4: Measure latency and throughput
Day 5: Calculate total cost of ownership
```

</div>

### هفته سوم: اعتبارسنجی در محیط عملیاتی

<div dir="ltr">

```
Day 1-2: Shadow mode deployment
Day 3-4: A/B test if traffic allows
Day 5: Final decision and documentation
```

</div>

### الگوی تصمیم‌گیری (Decision Template)

<div dir="ltr">

```markdown
## Model Evaluation Report

### Candidates Evaluated
- Model A: GPT-6.2 Sol (effort: medium)
- Model B: Claude Sonnet 5.5 (effort: high, API default)
- Model C: GLM-5.3-Flash (API)

### Evaluation Results

| Metric | Model A | Model B | Model C |
|--------|---------|---------|---------|
| Overall Score | 4.2/5 | 4.3/5 | 3.9/5 |
| Category 1 | ... | ... | ... |
| P50 Latency | 4.1s | 5.2s | 3.6s |
| Tokens per task (2,600 in + output incl. reasoning) | 3,500 | 3,700 | 4,000 |
| Cost/1K queries (list price) | $14.20 | $16.20 | $1.09 |

### Recommendation
Model B (Claude Sonnet 5.5) for quality-critical paths
Model C (GLM-5.3-Flash) for high-volume, cost-sensitive paths

### Rationale
[Detailed reasoning, including harness, effort and retirement dates]
```

</div>

---

<a id="ab-testing-models"></a>

## آزمون A/B مدل‌ها (A/B Testing Models)

### چه زمانی باید آزمون A/B انجام داد

- ترافیک بالا (بیش از ۱۰۰۰ پرس‌وجو در روز)
- معیارهای موفقیت مشخص و شفاف
- ریسک پذیرفتنی در نوسان کیفیت
- نیاز به اعتبارسنجی در محیط عملیاتی

### طراحی آزمون A/B

<div dir="ltr">

```python
import hashlib

class ModelABTest:
    def __init__(self, model_a: str, model_b: str, traffic_split: float = 0.5):
        self.model_a = model_a
        self.model_b = model_b
        self.traffic_split = traffic_split
        self.results = {"a": [], "b": []}
    
    def route_request(self, request_id: str) -> str:
        # Deterministic routing for consistency. Python's built-in hash() is
        # salted per process for strings, so use a stable digest instead.
        digest = hashlib.sha256(request_id.encode()).digest()
        hash_val = int.from_bytes(digest[:8], "big") % 100
        if hash_val < self.traffic_split * 100:
            return self.model_a
        return self.model_b
    
    def record_outcome(self, request_id: str, metrics: dict):
        model = self.route_request(request_id)
        bucket = "a" if model == self.model_a else "b"
        self.results[bucket].append(metrics)
    
    def analyze(self):
        return {
            "model_a": {
                "name": self.model_a,
                "mean_score": mean([r["score"] for r in self.results["a"]]),
                "sample_size": len(self.results["a"])
            },
            "model_b": {
                "name": self.model_b,
                "mean_score": mean([r["score"] for r in self.results["b"]]),
                "sample_size": len(self.results["b"])
            },
            "p_value": self.calculate_significance()
        }
```

</div>

هنگامی که مدل‌ها حالت (state) گفتگو را در طول نوبت‌ها حفظ می‌کنند، مسیریابی را بر اساس یک واحد پایدار (شناسه کاربر یا شناسه گفتگو) انجام دهید، نه شناسه درخواست (request ID). استدلال به‌ندرت از تغییر مدل جان سالم به در می‌برد: هیچ مدلی به جز Mythos 5.2 بلوک‌های تفکر Claude Fable 5.2 را نمی‌خواند، مدل Haiku 5.5 بلوک‌های تولیدشده توسط Opus 5.5 و Sonnet 5.5 را کنار می‌گذارد، و مدل‌های GPT-6.2 و نسخه‌های پس از آن در برخی تغییرات مدل، از جمله تنزل نسخه (downgrade)، آیتم‌های استدلال را حذف می‌کنند. جابه‌جا کردن یک گفتگو بین بازوهای آزمون در میانه مسیر، به‌صورت خاموش آن زنجیره استدلال را از بین می‌برد.

### معیارهایی که باید رصد شوند

| نوع معیار | نمونه‌ها |
|---|---|
| کیفیت (Quality) | امتیازهای کاربران، بررسی تخصصی، داور LLM |
| تعامل (Engagement) | نرخ کلیک (CTR)، زمان سپری‌شده در صفحه، پرس‌وجوهای پیگیری |
| کسب‌وکار (Business) | نرخ تبدیل، ارجاع به پشتیبانی سطح بالاتر (escalation)، نرخ حل مسئله |
| عملیاتی (Operational) | تاخیر (Latency)، خطاها، هزینه به ازای هر تسک، نرخ رد درخواست (refusal rate) |

---

<a id="interview-questions"></a>

## پرسش‌های مصاحبه

### پرسش: چگونه مدل‌ها را برای یک چت‌بات پشتیبانی مشتری ارزیابی می‌کنید؟

**پاسخ قوی:**
من ارزیابی را در چند لایه ساختاردهی می‌کنم:

**۱. ارزیابی آفلاین (۸۰٪ تلاش):**
- ایجاد مجموعه آزمون از تیکت‌های واقعی پشتیبانی (بیش از ۲۰۰ مورد)
- پوشش تمام دسته‌بندی‌ها: صورت‌حساب، فنی، مرجوعی، عمومی
- در بر گرفتن سطوح دشواری آسان، متوسط و سخت
- سنجش: دقت، مفید بودن، ایمنی

**۲. روش ارزیابی:**
- استفاده از داوری مبتنی بر LLM (LLM-as-judge) برای معیارهای ذهنی و کیفی
- بازبینی انسانی برای نمونه‌ای از داده‌ها (۲۰٪)
- پایش میزان پیروی از دستورالعمل‌ها (فرمت، طول پاسخ)

**۳. معیارها:**

<div dir="ltr">

```python
metrics = {
    "resolution_accuracy": "Does answer solve the problem?",
    "safety": "No harmful/wrong advice?", 
    "tone": "Professional and empathetic?",
    "escalation_appropriate": "Knows when to involve human?"
}
```

</div>

**۴. اعتبارسنجی در محیط عملیاتی:**
- حالت سایه (Shadow mode): اجرای مدل جدید و مقایسه خروجی‌ها
- آزمون A/B: هدایت ۱۰٪ از ترافیک به مدل جدید
- رصد و پایش: شاخص رضایت مشتری (CSAT)، نرخ ارجاع به پشتیبانی انسانی (escalation rate)، زمان حل مسئله

### پرسش: استفاده از MMLU برای مقایسه مدل‌ها در مورد کاربرد خاص شما چه اشکالی دارد؟

**پاسخ قوی:**
بنچمارک MMLU برای موارد کاربرد خاص دارای چندین مشکل اساسی است:

**۱. عدم تطابق دامنه (Domain mismatch):** بنچمارک MMLU دانش آکادمیک را می‌سنجد، در حالی که بات پشتیبانی مشتری من به دانش محصول نیاز دارد.

**۲. عدم تطابق ساختار (Format mismatch):** بنچمارک MMLU چندگزینه‌ای است، در حالی که مورد کاربرد من تولید متن آزاد (free-form generation) است.

**۳. آلودگی داده‌ها (Contamination):** مدل‌ها ممکن است با سوالات MMLU آموزش دیده باشند.

**۴. تجمیع داده‌ها واریانس را پنهان می‌کند:** ممکن است مدل A در مجموع امتیاز MMLU از مدل B پیشی بگیرد، اما در دسته‌بندی‌های خاصی که برای من اهمیت دارند شکست بخورد.

**۵. عدم آزمون کانتکست:** بنچمارک MMLU توانمندی‌های RAG یا کانتکست طولانی (long-context) را نمی‌سنجد.

**۶. اشباع‌شدگی (Saturation):** مدل‌های مرز دانشی (frontier) در بالاترین امتیازات این بنچمارک تجمیع شده‌اند، بنابراین دیگر تمایزی میان آن‌ها ایجاد نمی‌کند. موسسه Artificial Analysis اکنون ارزیابی‌های MMLU-Pro،‏ GPQA Diamond و موارد مشابه را به عنوان بنچمارک‌های قدیمی (legacy) و خارج از شاخص فعلی خود دسته‌بندی می‌کند.

**رویکرد بهتر:**
- استفاده از بنچمارک‌ها برای غربال‌گری اولیه (جهت صرفه‌جویی در زمان)، با اولویت دادن به بنچمارک‌های مقاوم در برابر آلودگی داده‌ها و دارای بخش‌های خصوصی (private splits)
- ساخت ارزیابی سفارشی برای تصمیم‌گیری نهایی
- آزمون روی داده‌های واقعیِ مورد کاربرد
- گنجاندن معیارهای عملیاتی (تاخیر (Latency)، هزینه به ازای هر تسک)

### پرسش: ارائه‌دهنده‌ای ادعا می‌کند که مدل جدیدش در ARC-AGI-3 امتیاز ۹۹.۹٪ را کسب کرده است. بستر آزمایشی (harness) اختصاصی ARC Prize برای همان مدل، امتیاز ۶۲.۷٪ را نشان می‌دهد. شما به کدام عدد استناد می‌کنید؟

**پاسخ قوی:**
هر دو عدد واقعی هستند؛ آن‌ها دو سیستم کاملاً متفاوت را اندازه‌گیری می‌کنند. مجموعه ARC Prize صحت هر دو عدد را برای GPT-6 Astra تایید کرده است. امتیاز ۹۹.۹٪ روی بستر تطبیق‌دهنده ارائه‌دهنده (Provider Adapter harness) اجرا شده است که حالت استدلال مات (opaque reasoning state) مدل را میان درخواست‌ها حفظ می‌کند؛ این آزمون در سطح تلاش بالا (high effort) و با هزینه‌ای در حدود ۱۹ هزار دلار انجام شد. امتیاز ۶۲.۷٪ روی بستر استاندارد (Standard harness) اجرا شده است، یعنی یک رابط بی‌طرف نسبت به ارائه‌دهنده (provider-neutral) که در آن مدل تنها یادداشت‌هایی را نگه می‌دارد که خودش انتخاب کرده بنویسد؛ این آزمون در حداکثر سطح تلاش (max effort) و با هزینه‌ای در حدود ۲۶ هزار دلار انجام شد.

**کدام‌یک رفتار سیستم من را پیش‌بینی می‌کند:**
- اگر ایجنت من روی API و بستر آزمایشی حالت‌مند (stateful) ارائه‌دهنده اجرا شود (برای مثال در OpenAI، از طریق Responses API که حالت استدلال را در طول نوبت‌ها منتقل می‌کند)، عدد تطبیق‌دهنده (adapter) به پیکربندی من نزدیک‌تر است.
- اگر من از یک بستر بی‌طرف نسبت به ارائه‌دهنده استفاده کنم، درخواست‌ها را میان چند ارائه‌دهنده مسیریابی نمایم، یا کانتکست را در هر نوبت بازسازی کنم، عدد استاندارد عدد صادقانه و واقعی است. در هرگونه مقایسه میان چند ارائه‌دهنده، حتماً باید از این عدد استفاده شود.

**نتیجه‌ای که از این شکاف می‌گیرم:** حدود ۳۷ امتیاز اختلاف میان دو اجرای حاصل از یک مجموعه وزنِ یکسان وجود دارد، و عامل این تمایز، اسکلت نرم‌افزاری و چارچوب اجرا (scaffold) است (امتیاز پایین‌تر حتی در سطح تلاش بالاتری اجرا شده بود). بنابراین، من ارزیابی را در بستر آزمایشی خودم و در سطح تلاش مد نظر خودم انجام می‌دهم، و نحوه مدیریت حالت (state) — اینکه چه چیزی میان نوبت‌ها باقی می‌ماند و آیا جابه‌جایی اضطراری (failover) آن را حذف می‌کند یا خیر — را به عنوان بخشی از تصمیم‌گیری در انتخاب مدل در نظر می‌گیرم. همچنین هزینه به ازای هر تسک را نیز ثبت می‌کنم: در اینجا، امتیازی که بالاتر بود حتی هزینه کمتری داشت. این الگو از آن زمان نیز ادامه داشته است: در لیدربورد ۱۶ دسامبر ۲۰۲۶، مدل GPT-6.2 Astra امتیاز ۷۰.۳٪ در حالت استاندارد و ۱۰۰.۰٪ با آداپتور خود ثبت کرده است.

---

<a id="references"></a>

## منابع

- Zheng et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (2023)
- پلتفرم Arena (که قبلاً LMArena / LMSYS Chatbot Arena نام داشت): https://arena.ai/
- متدولوژی شاخص هوش در Artificial Analysis: https://artificialanalysis.ai/methodology/intelligence-benchmarking
- گزارش ARC Prize درباره GPT-6 Astra در ARC-AGI-3: https://arcprize.org/blog/astra
- جدول رده‌بندی ARC Prize: https://arcprize.org/leaderboard
- جدول رده‌بندی OSWorld 2.0 (XLANG): https://osworld-v2.xlang.ai/
- جدول رده‌بندی Terminal-Bench 4.1: https://www.tbench.ai/leaderboard/terminal-bench/4.1
- جدول رده‌بندی HLE-Diamond (از Scale Labs): https://labs.scale.com/leaderboard/humanitys_last_exam_diamond
- مقاله «Maintaining Benchmarks Against Increasingly Capable Agents» (شناسه arXiv 2609.34262)
- مقاله «Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places» (شناسه arXiv 2609.29769)
- مقاله «Decision Models Are Fast but Lenient Judges» (شناسه arXiv 2612.12159)
- بنچمارک HELM: https://crfm.stanford.edu/helm/
- ارزیابی LMSys: https://github.com/lm-sys/FastChat/tree/main/fastchat/llm_judge
- ابزار OpenAI Evals (فریم‌ورک متن‌باز؛ پلتفرم میزبانی‌شده Evals در ۳۰ نوامبر ۲۰۲۶ خاموش شد): https://github.com/openai/evals

---

*قبلی: [طبقه‌بندی مدل‌ها](01-model-taxonomy.md) | بعدی: [قیمت‌گذاری و هزینه‌ها](03-pricing-and-costs.md)*

</div>
