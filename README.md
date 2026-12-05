# Ask the AI Command (Free Gemini)

> An /ask slash command that sends the member's question to Google Gemini and returns the answer in chat. It has a per-user cooldown, deferred reply, long answer trimming and error handling, with no extra packages. The model name and API key come from environment variables.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/ai-ask-command)

**Language:** JavaScript  
`Discord` `Discord.js` `Slash Commands` `AI` `Gemini` `Chatbot` `fetch` `Cooldown` `Bot` `Code`

## 🚀 Setup
1. Put the code in an `ask.js` file inside the `commands` folder
2. Create a free API key from Google AI Studio and put it in the `GEMINI_API_KEY` environment variable (never put it inside the code)
3. (Optional) change the model with the `GEMINI_MODEL` variable if you want another one
4. You need Node.js 18 or newer, then start the bot with the {{Run command}} and use `/ask question:...`

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `ask.js` داخل مجلد `commands`
2. أنشئ مفتاح API مجاني من Google AI Studio وضعه في متغير البيئة `GEMINI_API_KEY` (لا تضعه داخل الكود أبداً)
3. (اختياري) غيّر النموذج بمتغير `GEMINI_MODEL` لو تبي نموذجاً ثانياً
4. تحتاج Node.js 18 أو أحدث، ثم شغّل البوت عن طريق {{أمر التشغيل}} واستخدم `/ask question:...`

## 💻 Code

See [`ask.js`](ask.js).

## 📝 بالعربي

**كود أمر اسأل الذكاء الاصطناعي (Gemini مجاني)**

أمر سلاش /ask يرسل سؤال العضو لنموذج Google Gemini ويرجع الجواب في الشات. فيه كولداون لكل عضو، وتأجيل الرد، وقطع الجواب الطويل، ومعالجة الأخطاء، بدون أي مكتبة إضافية. اسم النموذج ومفتاح الـ API من متغيرات البيئة.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/ai-ask-command/releases)
