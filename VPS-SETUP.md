# ربط موقع ISUPERCHAMP بـ VPS مجاني

## الخيار الأفضل: Oracle Cloud (VPS حقيقي مجاني للأبد)

**الرابط:** https://www.oracle.com/cloud/free/

### ماذا تحصل مجاناً؟
- حتى **4 أنوية** و **24 GB RAM** (ARM)
- أو **2 سيرفرات صغيرة** AMD
- **200 GB** تخزين
- يعمل **24/7** ضمن حدود Always Free

> يطلب بطاقة للتحقق فقط — لا يُخصم مبلغ طالما داخل حدود Always Free.

### خطوات التسجيل (15–30 دقيقة)

1. افتح https://www.oracle.com/cloud/free/ وسجّل حساباً.
2. اختر **Home Region** قريب منك (مثلاً UAE إن وُجد، أو أقرب منطقة).
3. بعد التفعيل: **Compute → Instances → Create instance**
4. اختر:
   - **Image:** Ubuntu 22.04
   - **Shape:** `VM.Standard.A1.Flex` (Always Free) — 1 OCPU + 6 GB RAM كبداية
   - **Networking:** Public IP
   - **SSH key:** أنشئ مفتاحاً أو الصق مفتاحك العام
5. **Create** — انتظر حتى الحالة `Running`.
6. انسخ **Public IP** من لوحة Oracle.

### فتح المنافذ (مهم)

في Oracle: **Networking → Virtual Cloud Networks → Security List → Ingress Rules**

| المنفذ | المصدر | الوصف |
|--------|--------|--------|
| 22 | 0.0.0.0/0 | SSH |
| 80 | 0.0.0.0/0 | HTTP |
| 443 | 0.0.0.0/0 | HTTPS |

---

## رفع الموقع على السيرفر (من Windows)

### 1) اتصل بالسيرفر (PowerShell)

```powershell
ssh -i "C:\path\to\your-key.key" ubuntu@YOUR_SERVER_IP
```

### 2) على السيرفر — شغّل سكربت الإعداد مرة واحدة

```bash
curl -sL https://raw.githubusercontent.com/YOUR_REPO/setup-vps.sh | bash
```

أو انسخ مجلد المشروع ثم:

```bash
cd /var/www/isuperchamp
sudo bash scripts/setup-vps.sh
```

### 3) من جهازك — ارفع الملفات

```powershell
scp -i "C:\path\to\your-key.key" -r "C:\Users\MR.MOSTAFA\Desktop\سمارت\*" ubuntu@YOUR_SERVER_IP:/var/www/isuperchamp/
```

### 4) ربط الدومين isuperchamp.com

في لوحة الدومين (DNS):

| النوع | الاسم | القيمة |
|-------|--------|--------|
| A | @ | IP السيرفر |
| A | www | IP السيرفر |

ثم على السيرفر:

```bash
sudo certbot --nginx -d isuperchamp.com -d www.isuperchamp.com
```

---

## بدائل مجانية (بدون VPS)

| الخدمة | مناسب لـ | الرابط |
|--------|----------|--------|
| **Cloudflare Pages** | موقع HTML ثابت (مشروعك) | https://pages.cloudflare.com |
| **Netlify** | نفس الشيء + سهل | https://www.netlify.com |
| **GitHub Pages** | مجاني مع GitHub | https://pages.github.com |

مشروعك **HTML ثابت** — Cloudflare Pages كافٍ ولا يحتاج VPS، ويمكن ربط `isuperchamp.com` مباشرة.

---

## ملاحظة عن isuperchamp.com الحالي

الدومين يشير الآن لمتجر **WordPress/WooCommerce**. لاستبداله بهذا المشروع:
- إما تغيّر DNS للسيرفر الجديد
- أو تبقى ووردبريس وتستخدم هذا المشروع على subdomain مثل `shop.isuperchamp.com`

---

## مساعدة

بعد ما تنشئ VPS وترسل لي **IP السيرفر** ونوع النظام (Ubuntu)، أقدر أجهّز لك أوامر جاهزة مخصصة لحالتك.
