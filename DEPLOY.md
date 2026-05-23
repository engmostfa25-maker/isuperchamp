# نشر موقع ISUPERCHAMP على isuperchamp.com

## الملفات المطلوبة على السيرفر

ارفع كل محتويات المجلد إلى `public_html` أو جذر الدومين:

```
index.html
products.html
about.html
admin.html
robots.txt
sitemap.xml
.htaccess
assets/
```

## ربط الدومين

1. في لوحة الاستضافة (cPanel / Cloudflare)، اربط `isuperchamp.com` و `www.isuperchamp.com` بمجلد الموقع.
2. فعّل شهادة SSL (HTTPS) — ملف `.htaccess` يوجّه تلقائياً لـ HTTPS.
3. تأكد أن `https://isuperchamp.com/sitemap.xml` يعمل لمحركات البحث.

## لوحة الأدمن

- الرابط: `https://isuperchamp.com/admin.html`
- محمية بـ **اسم مستخدم + كلمة مرور** (جلسة 12 ساعة)
- زر **خروج** في أعلى اللوحة
- **مهم:** لا تضع رابطاً للأدمن في الصفحات العامة
- لتغيير كلمة المرور: عدّل `PASS_HASH` في `assets/js/admin-auth.js` (SHA-256 للكلمة الجديدة)

## البنرات الدعائية

1. افتح `admin.html`
2. قسم «البنرات الدعائية»
3. ارفع الصور — تظهر تلقائياً في:
   - الصفحة الرئيسية (`promo-banners-home`)
   - صفحة المتجر (`promo-banners`)

## ملاحظة عن البيانات

المنتجات والسلة والبنرات تُخزَّن في **localStorage** بالمتصفح. للإنتاج الكامل مع قاعدة بيانات مشتركة بين كل الزوار، يلزم لاحقاً backend (PHP/Node) أو WooCommerce مثل الموقع الحالي على [isuperchamp.com](https://isuperchamp.com/).

## نشر على Vercel

لأن المشروع موقع ثابت HTML/CSS/JS، يمكن نشره مباشرة على Vercel من جذر المشروع.

1. سجّل دخولك في Vercel:
   - `npm install -g vercel`
   - `vercel login`
2. من داخل مجلد المشروع شغّل:
   - `vercel`  # للنشر التجريبي
   - `vercel --prod`  # للنشر في البيئة الحية
3. استخدم `vercel.json` الموجود في الجذر لتأكيد أن جميع الملفات الثابتة تُنشر كما هي.
4. إذا أردت ربط دومين خاص، استخدم لوحة Vercel وقم بإضافة `isuperchamp.com` و`www.isuperchamp.com`.

> ملاحظة: إذا لم يكن المشروع مرتبطًا بمستودع Git، يمكن نشره محليًا من خلال CLI. إذا كان لديك مستودع Git، فربط المشروع من Vercel Dashboard هو الأسهل.

## التحقق بعد النشر

- [ ] الصفحة الرئيسية تعرض البنر
- [ ] السلة والواتساب يعملان
- [ ] المتجر والفلاتر يعملان
- [ ] روابط التواصل صحيحة (+971 585160285)
