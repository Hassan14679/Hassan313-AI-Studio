<p align="center">
  <img src="docs/screenshots/logo.png" alt="Hassan313 AI logo" width="220">
</p>

<h1 align="center">Hassan313 AI</h1>

<p align="center">
  تطبيق ذكاء اصطناعي متكامل لأجهزة Android، يجمع المحادثة وتوليد الصور والصوت والتعامل مع الملفات في مكان واحد.
</p>

<p align="center">
  <b>Kotlin</b> • <b>Jetpack Compose</b> • <b>Groq</b> • <b>Gemini</b> • <b>OpenAI-compatible APIs</b> • <b>ElevenLabs</b>
</p>

---

## 📱 نظرة عامة

**Hassan313 AI** تطبيق Android مفتوح المصدر لمحادثة نماذج الذكاء الاصطناعي، مع دعم تعدد مزودي API وإمكانية تخصيص إعدادات كل مزود ونموذج. يتضمن التطبيق أدوات للمحادثة والصور والصوت والملفات، إضافة إلى استوديوهات مستقلة للصوت.

بُني التطبيق باستخدام **Kotlin** و**Jetpack Compose**، ويمكن فتح المشروع وبناؤه من خلال **AndroidIDE**.

## ✨ المميزات

### 💬 المحادثات والذكاء الاصطناعي
- محادثات متدفقة (Streaming) لعرض الردود أثناء إنشائها.
- دعم واجهات OpenAI-compatible مثل Groq وOpenRouter وأي مزود يوفّر واجهة متوافقة.
- دعم Gemini من خلال واجهته الأصلية.
- إنشاء عدة محادثات وحفظها، مع إمكانية اختيار المزود والنموذج لكل محادثة.
- جلب قائمة النماذج المتاحة والبحث فيها تلقائياً.

### 🖼️ الصور والملفات
- إرفاق الصور والملفات النصية والأكواد والملفات الصوتية.
- إرسال الفيديو عبر Gemini.
- توليد الصور عبر نماذج Gemini أو OpenAI المدعومة.
- إمكانية تفعيل توليد الصور تلقائياً عند طلب إنشاء صورة في المحادثة.

### 🎙️ الصوت
- تحويل الكلام إلى نص (Speech to Text) باستخدام Whisper عبر Groq أو OpenAI.
- توليد الصوت العربي والإنجليزي عبر Groq Orpheus.
- **ElevenLabs Voice Studio** لتحويل النص إلى صوت وأدوات صوتية إضافية يدعمها المزود.
- مشغل صوت داخل التطبيق مع التشغيل والإيقاف والتنزيل.

### 🎨 الواجهة والإعدادات
- واجهة مبنية باستخدام Jetpack Compose وMaterial 3.
- أربعة ألوان قابلة للاختيار.
- التحكم بدرجة الإبداع (Temperature) والحد الأقصى للتوكنات.
- إدارة مزودي API: إضافة وتعديل وحذف الإعدادات.

---

## 🖼️ لقطات من التطبيق

### الشاشة الرئيسية
<p align="center">
  <img src="docs/screenshots/chat-home.jpg" alt="الشاشة الرئيسية للمحادثة" width="300">
</p>

### قائمة المحادثات
<p align="center">
  <img src="docs/screenshots/chat-sidebar.jpg" alt="قائمة المحادثات والقائمة الجانبية" width="300">
</p>

### إدارة مزودي API
<p align="center">
  <img src="docs/screenshots/api-settings.jpg" alt="إدارة واجهات API والإعدادات العامة" width="300">
</p>

### Media Studio — Groq Orpheus
<p align="center">
  <img src="docs/screenshots/media-studio-audio.jpg" alt="استوديو توليد الصوت عبر Groq Orpheus" width="300">
</p>

### Voice Studio — ElevenLabs
<p align="center">
  <img src="docs/screenshots/elevenlabs-voice-studio.jpg" alt="استوديو الصوت ElevenLabs" width="300">
</p>

---

## 🧰 التقنيات المستخدمة

| التقنية | الاستخدام |
|---|---|
| Kotlin 1.9.10 | لغة التطبيق |
| Jetpack Compose | بناء الواجهة |
| Material 3 | مكونات التصميم |
| OkHttp 4.12 | اتصالات الشبكة |
| Server-Sent Events (SSE) | بث الردود |
| Gemini API | المحادثة وتوليد الصور والوسائط المدعومة |
| Groq API | المحادثة والتفريغ الصوتي وOrpheus |
| OpenAI-compatible APIs | الاتصال بمزودات متوافقة |
| ElevenLabs API | أدوات الصوت |

## 📋 معلومات التطبيق

| البند | القيمة |
|---|---|
| الاسم | Hassan313 AI |
| Package ID | `com.hassan313.ai` |
| الإصدار | `3.0.2-androidide-rv2` |
| Version Code | `5` |
| أقل إصدار Android | Android 6.0 (API 23) |
| Compile SDK | 34 |
| Target SDK | 34 |
| JDK | 17 |
| Gradle | 8.1.1 |
| Android Gradle Plugin | 8.1.0 |
| Kotlin | 1.9.10 |

## ⚙️ البناء من AndroidIDE

1. نزّل أو انسخ المستودع إلى جهاز Android.
2. افتح مجلد المشروع في **AndroidIDE**.
3. انتظر اكتمال Gradle Sync.
4. نفّذ **Build** أو شغّل الأمر التالي من الطرفية:

```bash
./gradlew assembleDebug
```

5. ستجد ملف APK التجريبي في:

```text
app/build/outputs/apk/debug/
```

## 🔑 إعداد مفاتيح API

من داخل التطبيق افتح **API Management** ثم أضف المزود وأدخل بيانات الاتصال الخاصة به.

| المزود | Base URL / مكان الإعداد | الاستخدام المذكور في المشروع |
|---|---|---|
| Groq | `https://api.groq.com/openai/v1` | المحادثة والتفريغ الصوتي وOrpheus |
| Gemini | `https://generativelanguage.googleapis.com/v1beta` | المحادثة والوسائط المدعومة |
| OpenAI | `https://api.openai.com/v1` | المحادثة والصور والتفريغ الصوتي |
| ElevenLabs | من Voice Studio | أدوات الصوت |

> **ملاحظة:** توفر الميزة يعتمد على النموذج وخطة المزود وحدود الاستخدام وإعدادات الحساب. قد تتطلب بعض ميزات توليد الصور تفعيل الفوترة لدى المزود.

## 🔐 الأمان والخصوصية

- لا يتضمن المستودع مفاتيح API جاهزة.
- مفتاح ElevenLabs يُحفظ باستخدام Android Keystore.
- وفقاً للتوثيق الحالي للمشروع، مفاتيح المزودات الأخرى تُحفظ في مساحة التطبيق الخاصة عبر SharedPreferences دون تشفير إضافي.
- لا تضع مفاتيح API داخل ملفات المصدر أو ترفعها إلى GitHub.
- استخدم ملف `.gitignore` لتجنب رفع الملفات المحلية والأسرار.

## 📁 بنية المشروع

```text
app/src/main/java/com/novaai/app/
├── MainActivity.kt
├── Providers.kt
├── MediaStudio.kt
└── ElevenLabsStudio.kt
```

## 👨‍💻 المطوّر والتواصل

- **Developer:** Hassan313
- **Telegram:** [@TTL9T](https://t.me/TTL9T)
- **Channel:** [t.me/ndnd115](https://t.me/ndnd115)

## 📄 الترخيص

لم يتم تحديد ترخيص للمشروع بعد. راجع `LICENSE_NOTE.txt` قبل إعادة الاستخدام أو التوزيع.

---

<p align="center">
  Made with Kotlin • Developed by <b>Hassan313</b>
</p>

Download the current version of the application 3.2.11.1 
https://github.com/Hassan14679/Hassan313-AI-Studio/raw/refs/heads/main/base.apk
