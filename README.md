<p align="center">
  <img src="docs/screenshots/logo.png" alt="Hassan313 AI" width="200">
</p>

<h1 align="center">Hassan313 AI</h1>

تطبيق Android مفتوح المصدر لمحادثة الذكاء الاصطناعي مع الصوت والصور والملفات، مبني بـ Kotlin وJetpack Compose، ومصمم ليُبنى مباشرةً من داخل **AndroidIDE**.

An open-source Android AI chat app with voice, image, and file support, built with Kotlin and Jetpack Compose. Designed to build directly inside AndroidIDE.

---

## المميزات

### المحادثة
- محادثة متدفقة (Streaming) مع أي مزود متوافق مع OpenAI: Groq، OpenRouter، أو أي رابط مخصص.
- محادثة مباشرة مع **Gemini** بواجهته الأصلية.
- عدة محادثات محفوظة، وكل محادثة تختار API ونموذجها.
- جلب قائمة النماذج تلقائياً وبحث فيها.

### الصور والملفات
- إرفاق صور، وملفات نصية وأكواد (تُرسل كنص)، وملفات صوتية، وفيديو (مع Gemini).
- توليد صور عبر **Gemini** (`gemini-2.5-flash-image`) أو **OpenAI** (`gpt-image-1`، `dall-e-3`).
- التوليد يتفعّل تلقائياً إذا طلبت صورة في رسالتك ("ارسم..." أو "generate an image").

### الصوت
- **تفريغ صوتي (Speech to Text):** تسجيل داخل المحادثة يتحوّل لنص تلقائياً عبر Whisper (Groq أو OpenAI).
- **Media Studio:** توليد صوت عربي وإنجليزي عبر **Groq Orpheus**، وتوليد صور.
- **Voice Studio (ElevenLabs):** تحويل النص لصوت، تفريغ، حوار متعدد الأصوات، تغيير الصوت، تصميم صوت، استنساخ صوت فوري، عزل الصوت، مؤثرات صوتية، موسيقى، ودبلجة.

### الواجهة
- لون تمييز قابل للتغيير (4 ألوان).
- مشغّل صوت داخل البطاقة مع تحكم بالتشغيل والإيقاف والتنزيل.

---

## معلومات التطبيق

| البند | القيمة |
|---|---|
| الاسم | Hassan313 AI |
| اسم الحزمة (applicationId) | `com.hassan313.ai` |
| الإصدار | `3.0.2-androidide-rv2` (versionCode 5) |
| أدنى إصدار Android | 23 (Android 6.0) |
| الهدف | compileSdk 34 / targetSdk 34 |
| اللغة والواجهة | Kotlin 1.9.10، Jetpack Compose (Material 3) |
| الشبكة | OkHttp 4.12 مع بث SSE |
| المعمارية | ARM64 |
| المطوّر | Hassan313 • @TTL9T |

## واجهة التطبيق

| الشاشة الرئيسية | قائمة المحادثات | إدارة الـ APIs |
|---|---|---|
| ![الرئيسية](docs/screenshots/chat-home.jpg) | ![القائمة](docs/screenshots/chat-sidebar.jpg) | ![الإعدادات](docs/screenshots/api-settings.jpg) |

- **الشاشة الرئيسية:** تعرض اسم المحادثة والمزود والنموذج المختار، وفي الأسفل حقل الرسالة مع زر الصور والملفات، وزر التسجيل الصوتي، وزر الإرسال.
- **قائمة المحادثات:** درج جانبي يعرض كل المحادثات المحفوظة، مع زر محادثة جديدة وحذف لكل محادثة، وفي الأسفل الوصول إلى إدارة الـ APIs وVoice Studio وMedia Studio.
- **إدارة الـ APIs:** إضافة وتعديل وحذف المزودات، مع اختيار سريع للمزودات الجاهزة (Groq، Gemini، OpenAI، Numes AI، UnoRouter، CrowLLM، أو رابط مخصص). وفيها أيضاً الإعدادات العامة: لون التطبيق (4 ألوان)، ودرجة الإبداع (Temperature) من 0 إلى 2، والحد الأقصى للتوكنات (Max tokens).

## لقطات من ميزات الصوت والصور

| Media Studio • صوت Groq | Media Studio • صور |
|---|---|
| ![صوت Groq](docs/screenshots/media-studio-audio.jpg) | ![صور](docs/screenshots/media-studio-image.jpg) |

---

## المتطلبات

| العنصر | الإصدار |
|---|---|
| JDK | 17 |
| Gradle | 8.1.1 |
| Android Gradle Plugin | 8.1.0 |
| Kotlin | 1.9.10 |
| Compose Compiler | 1.5.3 |
| compileSdk / targetSdk | 34 |
| minSdk | 23 |
| المعمارية | ARM64 |

## البناء

1. انسخ المشروع إلى جهازك.
2. افتحه في **AndroidIDE**.
3. نفّذ **Sync** ثم **Build**، أو من الطرفية:
   ```bash
   ./gradlew assembleDebug
   ```
4. ثبّت الـ APK من `app/build/outputs/apk/debug/`.

## إعداد الـ APIs

افتح التطبيق ← **إدارة الـ APIs** ← **إضافة API**، واختر المزود:

| المزود | الرابط | الاستعمال |
|---|---|---|
| Groq | `https://api.groq.com/openai/v1` | دردشة، تفريغ، صوت Orpheus |
| Gemini | `https://generativelanguage.googleapis.com/v1beta` | دردشة، صور |
| OpenAI | `https://api.openai.com/v1` | دردشة، صور، تفريغ |
| ElevenLabs | من شاشة Voice Studio | صوت متقدم |

> ملاحظة: خطط Gemini المجانية لا تدعم توليد الصور (حصة صفر). تحتاج تفعيل الفوترة.

## الأمان

- **مفتاح ElevenLabs** يُحفظ مشفّراً عبر Android Keystore.
- **مفاتيح المزودات الأخرى** تُحفظ في SharedPreferences داخل مساحة التطبيق الخاصة بدون تشفير. هذا تحسين مقبل.
- المشروع لا يحتوي على أي مفاتيح API. لا تضف مفاتيحك إلى الكود، واستخدم `.gitignore` المرفق.

## الهيكل

```
app/src/main/java/com/novaai/app/
├── MainActivity.kt      الواجهة الرئيسية، المحادثة، إدارة الـ APIs
├── Providers.kt         Gemini، OpenAI، Whisper، Groq TTS، وأدوات مشتركة
├── MediaStudio.kt       شاشة الصوت (Groq) والصور
└── ElevenLabsStudio.kt  شاشة ElevenLabs
```

## الترخيص

لم يُحدَّد بعد. See `LICENSE_NOTE.txt`.

---

## التواصل

- قناة تلكرام: [t.me/ndnd115](https://t.me/ndnd115)
- تواصل مباشر: [@TTL9T](https://t.me/TTL9T)

## Credits

Developed by Hassan313 • [@TTL9T](https://t.me/TTL9T) • Channel: [t.me/ndnd115](https://t.me/ndnd115)
