# مترجم الكوميكس للعربية — Comic Translator AR

أداة مجانية لترجمة القصص المصورة (الكوميكس) إلى العربية على جهازك الخاص، مع الحفاظ على الرسم ووضع الترجمة داخل البالونات. بدون حسابات، بدون اشتراكات.

Free tool to translate comics into Arabic on your own Windows PC, keeping the artwork and placing the translation inside the speech bubbles. No accounts, no subscriptions.

## الحالة الحالية: المرحلة ١ (v0.3.8)

الأداة الكاملة: تقرأ البالونات، تترجمها بترجمة جوجل المجانية (أونلاين، أدق نتيجة) أو بنموذج Aya Expanse 8B المحلي عند انقطاع الإنترنت، وترسم الترجمة مكان الأصل داخل حدود البالون.

### التشغيل (٤ خطوات)

1. نزّل `comic_translator_v0.3.8.zip` من [صفحة الإصدارات](../../releases) وفك الضغط عنه في أي مكان.
2. دبل-كليك على `translate.bat` واختار الصفحة من النافذة (أو اسحب الصفحة وأسقطها عليه). أول تشغيل يحمّل مكونات الأداة من الإنترنت (حوالي ٤٥٠ ميجا، مرة واحدة فقط).
3. للترجمة الأونلاين يكفي إنترنت شغال. وللعمل أوفلاين بالكامل: افتح `engine.txt` واكتب `aya` — ساعتها تحتاج Ollama ونموذج `aya-expanse:8b`.
4. التفاصيل في ملف `README_AR.txt` داخل الحزمة.

### مميزات v0.3.8

- أربعة محركات ترجمة بالترتيب: مفتاح Gemini مجاني من AI Studio في ملف `key.txt` (يرى صورة الصفحة ويصحح أخطاء القراءة بنفسه، أدق نتيجة)، ثم ترجمة جوجل المجانية، ثم النموذج المحلي Aya عند انقطاع الإنترنت — واختيار المحرك من `engine.txt`.
- كل بالون يُكشف ويُترجم كاملاً — الجمل داخل البالون الواحد تُجمّع معاً قبل الترجمة فلا تتقطع الترجمة، والمسح صار نظيفاً بدون بقايا حروف. عنوان الصفحة يُترك كما هو حتى لو لاصق أول بالون، والمؤثرات الصوتية تُترك برسمها حتى لو قرأها الماسح بحروف مختلفة قليلاً، والنص فوق رسم ملون يُمسح حرفاً حرفاً ويُرسم بهالة خفيفة بدل مستطيل لون.
- الترجمة تُرسم داخل حدود البالون فقط مع هوامش أمان؛ وإذا لم توجد مساحة مناسبة يبقى الأصل كما هو بدلاً من صفحة مشوهة.
- عنوان الصفحة يُترك كما هو، والمؤثرات الصوتية الملونة داخل البالونات تبقى برسمها الأصلي.
- المؤثرات الصوتية لا تُترجم (قائمة قابلة للتعديل في `keep.txt`).
- ملف مراجعة لتعديل أي سطر قبل الرسم النهائي، وملف `log.txt` بجوار النتيجة لتشخيص أي مشكلة.
- يكتشف لغة الكوميكس تلقائياً (هولندي، فرنسي، إنجليزي، ألماني...) ويترجم منها، مع إمكانية تحديد اللغة يدوياً في `source_language.txt`.
- ملف `glossary.txt` لتثبيت ترجمة الأسماء والمصطلحات (مع المحرك المحلي).

## English

Current release (v0.3.8): reads speech bubbles in any language (auto-detected: Dutch, French, English, German...), translates them into Arabic with the free Google Translate endpoint by default — bubble text is sent to Google while translating — and falls back to the local Aya Expanse 8B model (via Ollama) when offline. Fully offline mode: write `aya` in `engine.txt`. Each bubble is detected, translated and lettered separately, strictly inside its own borders; page titles and colored sound effects are left untouched. Double-click `translate.bat` and pick a page, or drag a page onto it. First run downloads its components from the internet once (~450 MB, OCR models included).

**Requirements:** Windows 10/11, internet for the default engine, Ollama with `aya-expanse:8b` for offline mode, ~2 GB free disk space.

Older releases (v0.1-trial, v0.2-trial, v0.3-stage1, v0.3.1, v0.3.2, v0.3.3, v0.3.4, v0.3.5, v0.3.6, v0.3.7) were translation-quality trials and earlier launchers.
