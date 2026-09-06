<div align="center">

# موسوعة توثيق Orbiscreen

[![الإصدار](https://img.shields.io/badge/version-0.23.2-2563eb?style=flat-square&logo=semver)](https://github.com/shadow-x78/orbiscreen/releases)
[![الرخصة](https://img.shields.io/badge/license-GPL--3.0-dc2626?style=flat-square)](https://github.com/shadow-x78/orbiscreen/blob/main/LICENSE)
[![لغة البرمجة](https://img.shields.io/badge/rust-1.75%2B-16a34a?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![المنصة](https://img.shields.io/badge/platform-Linux%20%7C%20Android-9333ea?style=flat-square&logo=linux)](https://github.com/shadow-x78/orbiscreen)

**حوّل أي جهاز لوحي أو هاتف أندرويد إلى شاشة ثانية فائقة الأداء لنظام لينكس (Wayland و X11) بتأخير منخفض للغاية، مع ترميز العتاد، والتحكم العكسي باللمس والماوس والقلم.**

[English Documentation](Home) · [🚀 دليل البدء السريع](Getting-Started) · [🔧 حل المشاكل](Troubleshooting-&-FAQ)

</div>

---

## 🌟 أبرز مميزات المشروع

- **شاشات افتراضية مدمجة في نظام لينكس**:
  - **KDE Plasma (Wayland)**: شاشة افتراضية حقيقية بدون صلاحيات جذر (Rootless) عبر بروتوكول `zkde-screencast` ودون ظهور أي نوافذ لمشاركة الشاشة.
  - **wlroots (Sway و Hyprland)**: إنشاء شاشة افتراضية headless بسلاسة عبر بروتوكولات Compositor.
  - **GNOME و COSMIC و X11**: دعم الشاشات الافتراضية على مستوى النواة عبر مشغل `evdi`.
- **ترميز فيديو عتادي فائق السرعة**:
  - دعم بطاقات NVIDIA عبر NVENC، وبطاقات Intel و AMD عبر VA-API، مع توفر الترميز البرمجي الاحتياطي (OpenH264 / x264).
  - نقل الفيديو عبر تدفق MPEG-TS / H.264 بتأخير منخفض جداً لا يتعدى 40 ملي ثانية (60 إطاراً في الثانية دون تقطيع).
- **تحكم عكسي متكامل باللمس والفأرة**:
  - **شاشة لمس افتراضية متعددة اللمس (Multi-Touch)**: دعم بروتوكول Evdev Type-B Slots ونقل الإيماءات كالتكبير والتمرير بإصبعين.
  - **لوحة لمس وفأرة افتراضية (Touchpad/Mouse)**: حركة مؤشر فائقة السلاسة والنقر بزر الفأرة الأيمن والأيسر.
  - **لوحة مفاتيح افتراضية**: إرسال الأزرار والاختصارات مباشرة عبر بروتوكول `uinput`.
  - **دعم الأقلام الرقمية (Stylus & Tablets)**: دعم حساسية الضغط وزوايا الميل لقلم S-Pen وأجهزة الرسم اللوحية.
- **توصيل مباشر عبر USB بدون ADB (Zero ADB)**:
  - دعم بروتوكول **Android Open Accessory (AOA)** المباشر، لا حاجة لتفعيل خيارات المطورين أو USB Debugging.
  - اكتشاف تلقائي عبر الشبكة المحلية والواي فاي باستخدام **mDNS** (`_orbiscreen._tcp`).

---

## 📚 دليل التنقل في الويكي

| القسم | الوصف |
| :--- | :--- |
| 🚀 **[دليل البدء السريع (Getting Started)](Getting-Started)** | خطوات التثبيت على مختلف توزيعات لينكس وتطبيق الأندرويد، وكيفية بدء الاتصال الأول. |
| 🖥️ **[واجهات وخوادم العرض (Display Backends)](Display-Backends)** | شرح تفصيلي لبيئات Wayland (KDE Plasma, wlroots) وبيئات X11 ومشغل EVDI. |
| ⚡ **[ترميز الفيديو العتادي (Video Encoding)](Hardware-Video-Encoding)** | إعداد NVENC و VA-API وضبط الذاكرة المؤقتة لمنع التجمد والتشويش. |
| 🔌 **[الاتصال ونقل البيانات (Transport & Connectivity)](Transport-&-Connectivity)** | كيفية عمل التوصيل عبر USB (AOA) وإعداد قواعد udev والاتصال عبر الواي فاي. |
| 👆 **[التحكم باللمس والإدخال (Reverse Input Control)](Reverse-Input-Control)** | اللمس المتعدد، الفأرة الافتراضية، الأقلام الحساسة للضغط، وصلاحيات `uinput`. |
| ⚙️ **[الأوامر والإعدادات (CLI & Configuration)](CLI-&-Configuration)** | مرجع أوامر الطرفية (`start`, `stop`, `status`, `doctor`) وملف `config.toml`. |
| 🔧 **[حل المشاكل والأسئلة الشائعة (Troubleshooting & FAQ)](Troubleshooting-&-FAQ)** | أداة الفحص والإصلاح الذاتي `orbiscreen doctor`، وحل الشاشة السوداء أو مشاكل USB. |

---

## 🚀 البدء السريع في ثوانٍ

### 1. تشغيل الفحص الذاتي وإصلاح الصلاحيات:
```bash
orbiscreen doctor --fix
```

### 2. بدء تشغيل الخادم:
```bash
orbiscreen start
```

### 3. التوصيل عبر USB:
قم بتوصيل جهاز الأندرويد عبر كيبل USB، وافتح تطبيق **Orbiscreen** ووافق على طلب إذن الملحق (USB Accessory)، وستظهر الشاشة فوراً!

### 4. إيقاف الخادم:
```bash
orbiscreen stop
```
