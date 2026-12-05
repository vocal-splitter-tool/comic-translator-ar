# مترجم الكوميكس للعربية — Comic Translator AR

أداة مجانية لترجمة القصص المصورة (الكوميكس) إلى العربية على جهازك الخاص، مع الحفاظ على الرسم ووضع الترجمة داخل البالونات. بدون حسابات، بدون اشتراكات، وبدون رفع أي ملفات — كل المعالجة تتم على جهازك.

Free tool to translate comics into Arabic on your own Windows PC, keeping the artwork and placing the translation inside the speech bubbles. No accounts, no subscriptions, nothing uploaded — all processing is local.

## الحالة الحالية: تجربة جودة الترجمة (v0.1-trial)

أول خطوة هي تجربة صغيرة تقيس جودة الترجمة الآلية على جهازك قبل بناء الأداة الكاملة.

### خطوات التجربة (٣ خطوات)

1. نزّل وثبّت **Ollama** من [ollama.com/download](https://ollama.com/download) (بدون حساب، بدون صلاحيات مدير).
2. نزّل `comic_trial_v3.zip` من [صفحة الإصدارات](../../releases)، فك الضغط عنه، واضغط دبل-كليك على `run_trial.bat`. في أول تشغيل سينزّل النموذج (حوالي ٥ جيجا) ثم يعمل تلقائياً.
3. عند الانتهاء سيفتح ملف `trial_result.txt` — أرسله لنا. يعرض ترجمة النموذج بجانب ترجمة مرجعية بشرية لتقارن بنفسك.

**الخصوصية:** التجربة تتواصل مع localhost فقط؛ لا يُرفع أي شيء إلى الإنترنت.

**الإزالة الكاملة:** `ollama rm qwen3:8b` ثم إلغاء تثبيت Ollama من إعدادات ويندوز.

## English

Current release is a translation-quality trial: it downloads a local model (qwen3:8b via Ollama) and translates 10 test lines, showing the model output next to a human reference translation. Everything runs on localhost; nothing is uploaded.

**Requirements:** Windows 10/11, ~8 GB free disk space, 16 GB RAM recommended.
