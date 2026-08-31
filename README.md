# Human Mechanic — متجر المستلزمات الطبية 🦴💊🦷

متجر إلكتروني احترافي ومتجاوب بالكامل باسم **Human Mechanic** متخصص في بيع المستلزمات والمنتجات الطبية. تصميم حديث، سريع، ويدعم العربية والإنجليزية.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-✓-25D366?style=flat)
![License](https://img.shields.io/badge/License-MIT-0B1C33?style=flat)

**Live Demo:** بعد الرفع على GitHub Pages سيكون الرابط `https://USERNAME.github.io/human-mechanic/`

---

## ✨ المميزات

### 🛍️ واجهة المتجر
- **3 أقسام رئيسية:** العلاج الطبيعي 🦴 / الصيدلة 💊 / الأسنان 🦷 — فلترة فورية
- **منتجات ديناميكية 100%** من قاعدة البيانات (لا منتجات ثابتة في الكود)
- كل منتج: صورة عالية الجودة + اسم + سعر + وصف كامل + تفاصيل إضافية + كلمات بحث + تحديد الكمية + زر `اطلب الآن`
- **سلة مشتريات** تجمع عدة منتجات في رسالة واتساب واحدة
- تصميم متجاوب 100% (موبايل / تابلت / ديسكتوب)

### 🔍 البحث الاحترافي
- بحث فوري (Live Search) في: اسم المنتج / الوصف / القسم / الكلمات المفتاحية
- يدعم العربية والإنجليزية
- رسالة واضحة عند عدم وجود نتائج: `لم يتم العثور على منتجات مطابقة لبحثك.`

### 🧭 القائمة العلوية
- شعار Human Mechanic + زر البحث + السلة + قائمة **⋮**
- قائمة ⋮ تحتوي: الرئيسية / العلاج الطبيعي / الصيدلة / الأسنان / تواصل معنا / لوحة الإدارة

### 📩 تواصل معنا — ديناميكي بالكامل
- الأدمن يضيف أي منصة: WhatsApp / Facebook / Instagram / TikTok / Telegram / YouTube / Email / Phone / Messenger / X / LinkedIn ...
- الأيقونة تظهر **تلقائياً** حسب المنصة
- تحكم كامل: إضافة / تعديل / حذف / ترتيب / تفعيل-إخفاء

### 💬 الطلب عبر WhatsApp
- رقم واتساب **ديناميكي** من لوحة الإدارة (ليس ثابتاً في الكود)
- رسالة منظمة لمنتج واحد أو سلة كاملة:

```
مرحبًا Human Mechanic 👋
أريد طلب المنتج التالي:
اسم المنتج: [الاسم]
القسم: [القسم]
السعر: [السعر]
الكمية: [الكمية]
الإجمالي: [الإجمالي]
تفاصيل المنتج: [الوصف]
رابط الصورة: [URL]
```

### 🔐 لوحة الإدارة `/admin`
- رابط منفصل محمي بـ **Authentication حقيقي** (ليس إخفاء رابط فقط)
- منع أي مستخدم غير مصرح له من الإضافة/الحذف/التعديل
- إدارة المنتجات + وسائل التواصل + إعدادات المتجر + إعدادات الحساب (تغيير اسم المستخدم/البريد/كلمة المرور)

---

## 📁 هيكل المشروع

```
human-mechanic/
├── index.html          # واجهة المتجر الرئيسية
├── admin/
│   └── index.html      # لوحة الإدارة
├── css/
│   ├── style.css       # تصميم المتجر
│   └── admin.css       # تصميم لوحة الإدارة
├── js/
│   ├── db.js           # طبقة قاعدة البيانات (localStorage)
│   ├── app.js          # منطق المتجر
│   └── admin.js        # منطق الإدارة
├── assets/             # الصور والملفات
├── .gitignore
└── README.md
```

---

## 🚀 التشغيل المحلي

**الطريقة 1 — فتح مباشر (بدون سيرفر):**
```bash
# فقط افتح index.html في المتصفح
# يعمل مباشرة لأنه يعتمد على localStorage
```

**الطريقة 2 — سيرفر محلي:**
```bash
# Python
python -m http.server 8000
# ثم افتح http://localhost:8000

# أو VS Code Live Server
# كليك يمين على index.html > Open with Live Server
```

---

## 🔑 بيانات الدخول الافتراضية

| الحقل | القيمة |
|------|--------|
| **رابط الإدارة** | `admin/index.html` أو من ⋮ > لوحة الإدارة |
| **اسم المستخدم** | `admin` |
| **البريد** | `admin@human-mechanic.com` |
| **كلمة المرور** | `admin123` |

> ⚠️ غيّرها فوراً من **إعدادات الحساب** داخل اللوحة (يتطلب إدخال كلمة المرور الحالية).

---

## 🛠️ التقنيات

- **Frontend:** HTML5, CSS3 (Flex/Grid), Vanilla JavaScript
- **Icons:** Font Awesome 6.5
- **Fonts:** Tajawal + Inter (Google Fonts)
- **Database:** `localStorage` (سهل التحويل لـ Firebase / Supabase / API)
- **Auth:** SessionStorage + localStorage مع حماية حقيقية

---

## 🌐 الرفع على GitHub + GitHub Pages

### 1. إنشاء المستودع
```bash
git init
git add .
git commit -m "feat: Human Mechanic medical store - initial release"
git branch -M main
git remote add origin https://github.com/USERNAME/human-mechanic.git
git push -u origin main
```

### 2. تفعيل GitHub Pages
1. ادخل على المستودع في GitHub
2. `Settings` > `Pages`
3. `Source`: `Deploy from a branch`
4. `Branch`: `main` / `root` > `Save`
5. رابط موقعك سيكون: `https://USERNAME.github.io/human-mechanic/`

> 💡 الموقع Static بالكامل — لا يحتاج Backend ويعمل مباشرة على Pages.

---

## 🔄 التحويل لقاعدة بيانات حقيقية (اختياري)

الكود منظم بطبقة `DB` في `js/db.js:1` — لاستبدال `localStorage` بـ API:

```js
// مثال Firebase
// غيّر DB.getProducts() لتقرأ من Firestore
// و DB.addProduct() لتكتب في Firestore
```

---

## 📸 لقطات (Screenshots)

> أضف صور للمتجر هنا بعد التشغيل

- `index.html` — الصفحة الرئيسية + Hero + الأقسام
- `index.html#products` — شبكة المنتجات + البحث
- `index.html#contact` — وسائل التواصل الديناميكية
- `admin/index.html` — لوحة الإدارة + تسجيل الدخول

---

## 📝 الترخيص

MIT License — حر للاستخدام والتعديل.

---

## 💬 الدعم

للاستفسار: افتح Issue في المستودع أو تواصل عبر واتساب من صفحة `تواصل معنا`.

**Human Mechanic — مستلزماتك الطبية بجودة احترافية**
