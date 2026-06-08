# إعداد المتجر الرقمي

## الخطوة 1: إنشاء مشروع Firebase
1. اذهب إلى console.firebase.google.com
2. اضغط "Add project" وأعطِه اسماً
3. أوقف Google Analytics (اختياري)

## الخطوة 2: تفعيل الخدمات
- Firestore Database → Create Database → Start in production mode
- Authentication → Get Started → فعّل: Email/Password و Google
- Hosting → Get Started

## الخطوة 3: إعداد تطبيق الويب
- Project Settings → Your Apps → </> (ويب)
- سجّل التطبيق واحصل على firebaseConfig
- انسخها في ملف .env.local

## الخطوة 4: إضافة أول أدمن
1. شغّل الموقع وسجّل حساباً عادياً بإيميلك
2. اذهب لـ Firestore → users → ابحث عن مستندك
3. غيّر حقل role من "customer" إلى "admin"
4. الآن يمكنك الدخول لـ /admin

## الخطوة 5: نشر الموقع
npm install
npm run build
npx firebase login
npx firebase init hosting
npx firebase deploy

## الرابط النهائي
https://YOUR-PROJECT-ID.web.app
أرسله لزبائنك — يفتح مباشرة بدون أي إعداد!
