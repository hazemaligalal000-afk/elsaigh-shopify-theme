# Elsaigh Jewellery — Shopify Theme 2.0 (Impulse Luxury)

قالب متجر مجوهرات **الصايغ (Elsaigh)** الرسمي لمنصة **Shopify** مبني على معمارية **Shopify Online Store 2.0 (Impulse Architecture)**.

تم تصميم القالب بهوية فاخرة تجمع بين **البنفسجي الملكي الداكن (Royal Plum / Deep Purple `#4A154B`)** المستخرج من أحدث خطوط الموضة، والأسود الملكي **(`#000000`)** مع الأبيض النقي لإبراز قطع الذهب والألماس.

---

## 🎨 هوية الألوان (Brand Palette)
- **Primary Brand Color (اللون الأساسي):** `#4A154B` (البنفسجي الملكي الداكن)
- **Primary Hover (لون التمرير):** `#350E36`
- **Secondary Color (اللون الثانوي):** `#000000` (الأسود الفاخر)
- **Surface / Background (الخلفية):** `#FFFFFF` (أبيض نقي مريح للعين)
- **Accent Light / Prices (الأسعار والتفاصيل):** `#D896EA` / `#4A154B`

---

## 📁 هيكل الثيم (Shopify OS 2.0 Skeleton)
```text
elsaigh-shopify-theme/
├── layout/
│   └── theme.liquid                  # القالب الأساسي شامل content_for_header و content_for_layout
├── templates/
│   └── index.json                    # هيكل الصفحة الرئيسية المتوافق مع محرر شوبيفاي بالسحب والإفلات
├── sections/                         # 13 قسماً مستقلاً قابلاً للتخصيص
│   ├── announcement-bar.liquid       # شريط الإعلانات العلوي
│   ├── header.liquid                 # الترويسة والقوائم وشعار الصايغ وسلة المشتريات
│   ├── hero-carousel.liquid          # سلايدر الفيديوهات والبانرات التفاعلية
│   ├── category-tiles.liquid         # بطاقات الأقسام (سلاسل، خواتم، حلقان، أساور...)
│   ├── featured-collection.liquid    # قسم المنتجات الأكثر مبيعاً (Best Sellers)
│   ├── new-arrivals.liquid           # أحدث التشكيلات (New Arrivals)
│   ├── story-tiles.liquid            # بطاقات الحكايات وتاريخ الصايغ
│   ├── diamond-feature.liquid        # قسم مجوهرات الألماس الخاصة
│   ├── featured-collections-grid.liquid # تصنيف المجموعات حسب السعر
│   ├── positioning.liquid            # بانر الهوية "Designed to live with you"
│   ├── newsletter.liquid             # صندوق الاشتراك بالنشرة البريدية
│   ├── popup.liquid                  # نافذة الاختيار المنبثقة
│   └── footer.liquid                 # الفوتر الأسود الملكي وروابط المتجر
├── snippets/                         # المكونات والقصاصات القابلة لإعادة الاستخدام
├── config/
│   ├── settings_schema.json          # لوحة تخصيص الألوان والإعدادات داخل محرر شوبيفاي
│   └── settings_data.json            # الإعدادات الافتراضية المحفوظة
├── locales/
│   └── en.default.json               # ملف الترجمة والنصوص
└── assets/                           # الخطوط، الصور، ملفات التنسيق CSS، والجافاسكريبت JS
```

---

## 🚀 كيفية التثبيت على شوبيفاي (How to Install)

### الطريقة الأولى: رفع ملف الـ ZIP مباشرة (Direct Upload)
1. من لوحة تحكم شوبيفاي، توجه إلى **Online Store** > **Themes**.
2. اضغط على **Add theme** > **Upload zip file**.
3. قم باختيار ملف `elsaigh-shopify-theme.zip`.
4. اضغط **Publish** بعد اكتمال الرفع.

### الطريقة الثانية: الربط المباشر مع GitHub (Shopify GitHub Integration)
بفضل توافق هذا المستودع مع هيكل شوبيفاي القياسي، يمكنك ربطه بمتجرك مباشرة:
1. اذهب إلى **Online Store** > **Themes** > **Add theme** > **Connect from GitHub**.
2. اختر مستودع هذا المشروع.
3. سيقوم شوبيفاي بمزامنة أي تعديل على الكود مباشرة مع متجرك!

---

## 💻 المعاينة المحلية (Local Preview)
لتشغيل النسخة المحلية في أي وقت عبر خادم محلي:
```bash
python3 -m http.server 8080
```
ثم فتح: [http://localhost:8080](http://localhost:8080) في المتصفح.
