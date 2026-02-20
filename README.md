# 🏗️ أعمدة البيت — Home Pillars
### نظام إدارة بيانات الزبائن

---

## 📁 هيكل المشروع

```
home-pillars/
│
├── index.html                  ← الصفحة الرئيسية (HTML فقط، بدون CSS/JS)
│
├── css/
│   ├── variables.css           ← متغيرات الألوان والثيم
│   ├── base.css                ← ريسيت + أنيميشن + سبينر + توست
│   ├── auth.css                ← صفحة تسجيل الدخول والتسجيل
│   ├── layout.css              ← الشريط الجانبي + الـ Topbar + التخطيط
│   ├── components.css          ← أزرار + نماذج + جداول + مودالات + شارات
│   ├── pages.css               ← لوحة التحكم + الخريطة + المشرف + الملف الشخصي
│   └── responsive.css          ← تجاوب مع الجوال والتابلت
│
└── js/
    ├── firebase-config.js      ← إعداد Firebase + نقطة الدخول
    ├── state.js                ← الحالة المشتركة بين الملفات
    ├── helpers.js              ← دوال مساعدة (توست، تواريخ، هروب HTML...)
    ├── auth.js                 ← تسجيل دخول + تسجيل + خروج
    ├── realtime.js             ← مستمعو Firestore اللحظيون
    ├── render.js               ← جميع دوال رسم الـ DOM
    ├── customers.js            ← إضافة/تعديل/حذف/موافقة/أرشفة الزبائن
    └── ui.js                   ← التنقل + الشريط الجانبي + الثيم + الملف الشخصي
```

---

## 🚀 طريقة التشغيل

### الطريقة 1 — Firebase Hosting (موصى بها)
```bash
# 1. ثبّت Firebase CLI
npm install -g firebase-tools

# 2. سجل دخول
firebase login

# 3. ادخل مجلد المشروع
cd home-pillars

# 4. هيئ المشروع (اختر Hosting)
firebase init

# 5. ارفع الموقع
firebase deploy
```

### الطريقة 2 — Live Server (للتطوير المحلي)
```bash
# افتح المجلد في VS Code ثم شغّل Live Server
# أو استخدم:
npx serve .
```

> ⚠️ ملاحظة: لا يمكن فتح index.html مباشرة في المتصفح بسبب ES Modules.
> يجب استخدام خادم محلي أو Firebase Hosting.

---

## 🔐 إعداد أول مشرف (Admin)

بعد إنشاء أول حساب:

1. اذهب إلى **Firebase Console** → **Firestore Database**
2. افتح مجموعة `users`
3. اختر مستند المستخدم الخاص بك
4. غيّر حقل `role` من `user` إلى `admin`
5. الآن لديك صلاحيات كاملة!

---

## 🔥 Firebase Rules (مقترحة)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // المستخدمون يقرؤون ملفهم فقط
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == userId;
      allow update: if get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }

    // الزبائن
    match /customers/{customerId} {
      allow read:   if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role in ['admin', 'moderator'];
    }
  }
}
```

---

## ✨ المميزات

| الميزة | التفاصيل |
|--------|----------|
| 🔐 نظام صلاحيات | مشرف / مساعد / مستخدم |
| 👥 إدارة الزبائن | إضافة، تعديل، حذف، أرشفة |
| ⏳ نظام موافقة | المستخدم العادي يطلب، المشرف يوافق |
| 🔍 بحث فوري | بالاسم، الهاتف، الكلمات المفتاحية، المنطقة |
| 🗺️ خريطة | روابط مباشرة لـ Google Maps |
| 🌙 Dark/Light | وضعان مع تخصيص الألوان |
| 📱 متجاوب | يعمل على جميع الأجهزة |
| ⚡ لحظي | Firestore real-time listeners |

---

## 📞 الدعم

في حال وجود أي مشكلة، تحقق من:
- **Firebase Console → Authentication**: هل المستخدمون يظهرون؟
- **Firebase Console → Firestore**: هل توجد مجموعات `users` و `customers`؟
- **Browser Console (F12)**: هل توجد أخطاء؟
