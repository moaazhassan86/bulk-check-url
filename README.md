# Bulk URL Checker - Vercel Edition

أداة فحص جماعي للروابط تدعم Semrush و Moz APIs، جاهزة للنشر على Vercel مجاناً.

## ✨ الميزات

- 🛡️ **بدون مشاكل CORS** - الـ proxy يعمل تلقائياً
- 💰 **توفير API units** - كاش 30 يوم + dedup + cost estimator
- 🔐 **تخزين آمن للمفاتيح** - في Vercel Environment Variables
- 📊 **عداد API يومي** - حد أقصى لتجنب الاستهلاك الزائد
- 📥 **تصدير CSV** للنتائج
- 🚀 **مجاني على Vercel** - 100GB bandwidth شهرياً

---

## 🚀 طريقة النشر على Vercel (5 دقائق)

### الخطوة 1: إنشاء حساب Vercel
1. اذهب إلى **[vercel.com](https://vercel.com)**
2. سجّل دخول بـ GitHub أو Google أو إيميل

### الخطوة 2: رفع المشروع

**الطريقة الأسهل: Vercel CLI**

```bash
# تثبيت Vercel CLI (مرة واحدة فقط)
npm install -g vercel

# في مجلد المشروع
cd bulk-checker-vercel

# نشر
vercel

# اتبع التعليمات (اضغط Enter للقيم الافتراضية)
```

**الطريقة البديلة: عبر GitHub**

1. أنشئ repo جديد على GitHub
2. ارفع كل ملفات المجلد للـ repo
3. على Vercel: **Add New → Project → Import** اختر الـ repo
4. اضغط **Deploy** (بدون أي تعديلات)

### الخطوة 3: إضافة مفاتيح API (مهم للأمان)

بعد النشر:
1. افتح المشروع على Vercel Dashboard
2. **Settings → Environment Variables**
3. أضف:
   - `SEMRUSH_KEY` = مفتاحك من Semrush
   - `MOZ_TOKEN` = توكنك من Moz (JWT)
4. اختر **Production** و **Preview** و **Development**
5. اضغط **Save**
6. **Deployments → آخر deployment → Redeploy** لتطبيق المفاتيح

### الخطوة 4: الاستخدام

افتح الرابط الذي أعطاك Vercel (مثل `your-project.vercel.app`)
- لو وضعت المفاتيح في Environment Variables، **اترك حقول المفاتيح فارغة في الإعدادات**
- ابدأ بإدخال الروابط واضغط **Analyze URLs**

---

## 📁 هيكل المشروع

```
bulk-checker-vercel/
├── api/
│   └── proxy.js       ← Serverless function (CORS proxy)
├── index.html         ← الواجهة
├── vercel.json        ← إعدادات Vercel
└── package.json
```

---

## 🧪 التجربة محلياً (اختياري)

```bash
npm install -g vercel
cd bulk-checker-vercel
vercel dev
```

ثم افتح: `http://localhost:3000`

---

## 🔒 الأمان

- ✅ المفاتيح في Environment Variables = لا تظهر في كود المتصفح
- ✅ HTTPS تلقائي على Vercel
- ✅ يمكنك إضافة Vercel Password Protection لحماية الأداة من الزوار

---

## 💡 نصائح توفير API units

1. **استخدم الكاش**: نتائج كل دومين تُحفظ 30 يوم (قابل للتعديل)
2. **فعّل Skip Backlinks** لتوفير 40 units لكل دومين (لو ما تحتاج Authority Score)
3. **حدد حد يومي**: مثلاً 50 طلب/يوم لتجنب المفاجآت
4. **Auto-dedup**: لو الدومين مكرر في القائمة، يُفحص مرة واحدة فقط

---

## 📊 Vercel Free Tier Limits

- ✅ 100GB bandwidth شهرياً (يكفي لآلاف الطلبات)
- ✅ 100K serverless function invocations شهرياً
- ✅ 10 ثوانٍ وقت تنفيذ لكل طلب
- ✅ Custom domain مجاناً

كل هذا مجاناً وأكثر من كافي لأي استخدام شخصي أو فريق صغير.
