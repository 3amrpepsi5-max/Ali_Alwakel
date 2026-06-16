# 🪟 الوكيل للستائر

> موقع ويب احترافي لمحل الوكيل للستائر — بيع، تفصيل، وتركيب الستائر بالمنيا، مصر.

---

## 📋 نظرة عامة

موقع ويب واحد الصفحة (Single Page Application) مبني بـ HTML / CSS / JavaScript خالص — بدون مكتبات ثقيلة — مع دعم PWA للعمل أوفلاين.

### المميزات
- ✅ واجهة عربية كاملة RTL
- ✅ تصميم متجاوب (Mobile First)
- ✅ نموذج حجز يفتح واتساب مباشرة
- ✅ PWA — يعمل أوفلاين بعد أول زيارة
- ✅ Lazy loading عبر IntersectionObserver
- ✅ زر واتساب عائم دائم الظهور
- ✅ لا يعتمد على أي backend

---

## 📁 هيكل الملفات

```
curtains-shop/
├── index.html         ← الصفحة الرئيسية
├── manifest.json      ← إعدادات PWA
├── service-worker.js  ← التخزين المؤقت وأوفلاين
└── README.md
```

---

## ⚙️ التشغيل المحلي

```bash
# بدون خادم (افتح مباشرة)
open index.html

# أو باستخدام خادم بسيط
npx serve .
# ثم افتح http://localhost:3000
```

---

## 🚀 النشر على GitHub Pages

### الخطوة 1 — إنشاء المستودع
1. اذهب إلى [github.com/new](https://github.com/new)
2. اسم المستودع: `wakeel-curtains` (أو أي اسم)
3. اجعله **Public**
4. اضغط **Create repository**

### الخطوة 2 — رفع الملفات
```bash
git init
git add .
git commit -m "first commit: الوكيل للستائر"
git branch -M main
git remote add origin https://github.com/اسم-المستخدم/wakeel-curtains.git
git push -u origin main
```

### الخطوة 3 — تفعيل GitHub Pages
1. في المستودع → **Settings**
2. من القائمة الجانبية → **Pages**
3. Source: **Deploy from a branch**
4. Branch: **main** → folder: **/ (root)**
5. اضغط **Save**

بعد دقيقتين سيكون الموقع على:
```
https://اسم-المستخدم.github.io/wakeel-curtains/
```

---

## 🌐 النشر على Vercel (أسرع وأفضل)

```bash
# تثبيت Vercel CLI
npm i -g vercel

# من مجلد المشروع
vercel

# اتبع التعليمات — الموقع سيكون جاهزاً خلال 30 ثانية
```

أو ارفع المستودع على GitHub ثم:
1. اذهب إلى [vercel.com](https://vercel.com)
2. **New Project** → اختر المستودع
3. اضغط **Deploy** — خلاص ✓

---

## 📞 بيانات التواصل

| | |
|--|--|
| **المحل** | الوكيل للستائر |
| **واتساب / هاتف** | 01003402861 |
| **الإدارة** | علي الوكيل |
| **الموقع** | المنيا، مصر |

---

## 🎨 الألوان المستخدمة

| | Hex |
|--|--|
| ذهبي | `#C9A84C` |
| أرجواني داكن | `#0F0820` |
| كريمي | `#F5F0E8` |

---

*تم التطوير بـ HTML + CSS + JS خالص — خفيف وسريع على موبايل 4G*
