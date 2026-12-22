# بوت التدريب التعاوني

يبحث مرتين يوميًا عن فرص التدريب التعاوني في جدة ويرسل الجديد منها إلى تلجرام.

## 1. احصل على المفاتيح
لا ترسل هذه المفاتيح لأحد ولا تكتبها داخل الملفات.

| الاسم | من أين |
|---|---|
| `TELEGRAM_BOT_TOKEN` | في تلجرام افتح **@BotFather**، أرسل `/newbot`، واختر اسمًا. ثم افتح بوتك وأرسل له `/start` |
| `TAVILY_API_KEY` | https://app.tavily.com |
| `GEMINI_API_KEY` | https://aistudio.google.com/apikey (لا تفعّل الدفع) |

## 2. ارفع الملفات إلى GitHub
1. أنشئ مستودعًا جديدًا من https://github.com/new واختر **Public** ليبقى التشغيل مجانيًا.
2. اضغط **uploading an existing file** وارفع: `bot.py` و`config.json` و`seen.json` و`README.md`، ثم **Commit changes**.
3. اضغط **Add file ← Create new file**، واكتب في خانة الاسم `.github/workflows/bot.yml`،
   والصق محتوى الملف `bot.yml`، ثم **Commit changes**.

## 3. أضف المفاتيح
من **Settings ← Secrets and variables ← Actions ← New repository secret** أضف المفاتيح الثلاثة بأسمائها أعلاه.

## 4. اربطه بمحادثتك
1. من **Actions ← coop-bot** اضغط **Run workflow**. يرسل لك البوت رقم محادثتك.
2. أضف الرقم كمفتاح رابع باسم `TELEGRAM_CHAT_ID`.
3. اضغط **Run workflow** مرة ثانية. تصلك الفرص، أو رسالة أن البوت يعمل ولا يوجد جديد.

بعدها يعمل وحده قرابة 9:07 صباحًا و8:07 مساءً، وقد يتأخر GitHub قليلًا.

## التعديل
في `config.json`:
- `specialty`: تخصصك، مثل `"محاسبة"`. اتركه فارغًا لكل التخصصات.
- `city_queries`: عبارات البحث. كل عبارة تستهلك وحدة من Tavily في كل تشغيلة (الحد 1,000 شهريًا).

## إذا لم يعمل
افتح **Actions**، ثم آخر تشغيلة، واقرأ السطر الأخير في خطوة `python3 bot.py`:
- `Telegram: 401` رمز البوت خطأ. `Telegram: 403` أو `400` لم ترسل `/start` أو الرقم خطأ.
- `Tavily: 401` المفتاح خطأ. `Tavily: 432` انتهى رصيد الشهر.
- `Gemini: 400` أو `403` المفتاح خطأ. `Gemini: 429` وصلت الحد المجاني، ويعيد المحاولة في التشغيلة القادمة.
