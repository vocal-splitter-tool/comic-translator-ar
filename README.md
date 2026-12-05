# مترجم الكوميكس للعربية — Comic Translator AR

أداة مجانية لترجمة القصص المصورة (الكوميكس) إلى العربية على جهازك الخاص، مع الحفاظ على الرسم ووضع الترجمة داخل البالونات. بدون حسابات، بدون اشتراكات، وبدون رفع أي ملفات — كل المعالجة تتم على جهازك.

Free tool to translate comics into Arabic on your own Windows PC, keeping the artwork and placing the translation inside the speech bubbles. No accounts, no subscriptions, nothing uploaded — all processing is local.

## الحالة الحالية: المرحلة ١ (v0.3.4)

الأداة الكاملة للترجمة على جهازك: تقرأ البالونات، تترجمها بالعربي المصري (نموذج Aya Expanse 8B عبر Ollama)، وترسم الترجمة مكان الأصل في الصفحة.

### التشغيل (٤ خطوات)

1. نزّل `comic_translator_v0.3.4.zip` من [صفحة الإصدارات](../../releases) وفك الضغط عنه في أي مكان.
2. دبل-كليك على `translate.bat` واختار الصفحة من النافذة (أو اسحب الصفحة وأسقطها عليه). أول تشغيل يحمّل مكونات الأداة من الإنترنت (حوالي ٤٠٠ ميجا، مرة واحدة فقط) — بعدها تعمل بدون إنترنت.
3. تأكد أن Ollama يعمل وأن نموذج `aya-expanse:8b` موجود.
4. التفاصيل في ملف `اقرأني_أول_تجربة.txt` داخل الحزمة.

### المميزات

- ملف مراجعة لتعديل أي سطر قبل الرسم النهائي.
- رسائل نافذة التشغيل بالإنجليزية (v0.3.4 أصلح ظهور العربية كعلامات استفهام).
- ملف `glossary.txt` لتثبيت ترجمة الأسماء والمصطلحات.
- يمرر الفقاعات السابقة كسياق للمترجم لنتيجة أدق.
- يمنع أي حروف غير عربية في الترجمة النهائية.
- يكتشف لغة الكوميكس تلقائياً (هولندي، فرنسي، إنجليزي، ألماني...) ويترجم منها، مع إمكانية تحديد اللغة يدوياً في `source_language.txt`.
- تعبئة بيضاء نظيفة داخل شكل البالون فقط، ومسح الكلام عن الرسم بدون تغطيته.
- حجم خط موحد في بالونات الصفحة، والمؤثرات الصوتية تبقى بخطها الأصلي.

## English

Current release (v0.3.4) is the full local tool: it reads speech bubbles in any language (auto-detected: Dutch, French, English, German...), translates them into Egyptian Arabic (Aya Expanse 8B via Ollama), and draws the translation back into the page. Double-click `translate.bat` and pick a page, or drag a page onto it. First run downloads its components from the internet once (~400 MB); afterwards it works fully offline. Nothing about your pages is ever uploaded.

**Requirements:** Windows 10/11, Ollama with `aya-expanse:8b`, ~2 GB free disk space.

Older releases (v0.1-trial, v0.2-trial, v0.3-stage1, v0.3.1, v0.3.2, v0.3.3) were translation-quality trials and the first launcher.
