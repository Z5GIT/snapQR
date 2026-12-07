<div align="center">
  <img src="assets/readme/banner.png" alt="SnapQR — ساخت و اسکن کد QR" width="100%" />
  <br><br>
  <a href="#installation"><img src="assets/readme/btn-open.svg" alt="اجرای محلی" height="46" /></a>
  <a href="#project-structure"><img src="assets/readme/btn-source.svg" alt="سورس کد" height="46" /></a>
  <a href="#screenshots"><img src="assets/readme/btn-screens.svg" alt="تصاویر برنامه" height="46" /></a>
  <a href="#installation"><img src="assets/readme/btn-guide.svg" alt="راهنمای نصب" height="46" /></a>
  <br><br>
  <img src="assets/readme/badge-fa.svg" alt="رابط فارسی" height="30" />
  <img src="assets/readme/badge-glisse.svg" alt="Glisse Liquid Glass" height="30" />
  <img src="assets/readme/badge-pwa.svg" alt="PWA" height="30" />
  <img src="assets/readme/badge-local.svg" alt="ذخیره محلی" height="30" />
  <img src="assets/readme/badge-license.svg" alt="MIT" height="30" />
</div>

<p align="right" dir="rtl">
اسنپ‌کیوآر برای دو کار ساخته شده: خواندن کدهای QR و ساختن کدهایی که ظاهرشان دست خودتان باشد. برنامه به حساب کاربری یا سرور نیاز ندارد؛ موارد ذخیره‌شده در حافظه مرورگر همان دستگاه می‌مانند.
</p>

---

<h2 id="screenshots" align="right">تصاویر برنامه</h2>

<div align="center">
  <img src="assets/screenshots/overview.png" alt="پیش‌نمایش صفحات خانه، ساخت QR، اسکن و تنظیمات اسنپ‌کیوآر" width="100%" />
  <sub>پیش‌نمایش مفهومی چیدمان صفحات؛ تصویرها اسکرین‌شات واقعی از اجرای مرورگر نیستند.</sub>
</div>

---

<h2 id="features" align="right">امکانات</h2>

<div dir="rtl">

- **اسکن با دوربین:** خواندن QR با دوربین پشتی گوشی؛ دوربین فقط بعد از زدن دکمه شروع فعال می‌شود.
- **ساخت چند نوع کد:** لینک، متن، اطلاعات وای‌فای، ایمیل و شماره تلفن.
- **شخصی‌سازی QR:** انتخاب رنگ کد و زمینه، شکل مربع/گرد/نقطه‌ای و افزودن لوگوی دلخواه در مرکز.
- **کتابخانه:** نگهداری کدهای ساخته‌شده و اسکن‌شده، جست‌وجو، نشان‌کردن، کپی محتوا، دانلود تصویر و حذف.
- **خروجی PNG:** ذخیره تصویر QR با وضوح مناسب برای چاپ و اشتراک‌گذاری.
- **تم روشن، تیره و سیستم:** انتخاب از بخش تنظیمات.
- **بارگذاری مرحله‌ای:** موتور اسکن و کتابخانه تولید QR هنگام نیاز بارگذاری می‌شوند، نه در شروع برنامه.
- **نصب به شکل PWA:** در مرورگرهای سازگار می‌توان برنامه را به صفحه اصلی اضافه کرد.

</div>

<h3 align="right">ساخت QR با طرح دلخواه</h3>

<div dir="rtl">

برای ساخت، نوع محتوا را انتخاب کنید و اطلاعات لازم را وارد کنید. سپس یکی از رنگ‌بندی‌های آماده را بردارید یا رنگ‌ها را جداگانه تنظیم کنید. در صورت نیاز می‌توانید تصویر لوگو را اضافه کنید. خروجی با سطح تصحیح خطای بالا ساخته می‌شود تا فضای لوگو تا حدی قابل جبران باشد؛ با این حال، خوانایی هر طرح باید با چند گوشی مختلف بررسی شود.

</div>

---

<h2 id="installation" align="right">راه‌اندازی از سورس</h2>

```bash
git clone https://github.com/USERNAME/SnapQR.git
cd SnapQR
npm install
npm run dev
```

<div dir="rtl">

برای ساخت نسخه قابل انتشار:

</div>

```bash
npm run build
npm run preview
```

خروجی نهایی در پوشه `dist/` قرار می‌گیرد و می‌تواند روی هر هاست استاتیک با HTTPS منتشر شود.

<div dir="rtl">

**نیازمندی‌ها**

- Node.js نسخه ۲۰ یا بالاتر
- مرورگر به‌روز
- برای دسترسی دوربین: HTTPS یا `localhost`

</div>

---

<h2 id="project-structure" align="right">ساختار پروژه</h2>

```text
SnapQR/
├── public/
│   ├── icon.png
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── manifest.webmanifest
│   └── sw.js
├── src/
│   ├── lib/
│   │   ├── qr-design.js
│   │   ├── qr-payload.js
│   │   ├── qr.ts
│   │   └── storage.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── styles.css
├── tests/
├── docs/
├── assets/
│   └── source-icon-original.webp
└── README.md
```

---

<h2 align="right">حریم خصوصی</h2>

<div dir="rtl">

- محتوای QR برای ساخت، در همان مرورگر پردازش می‌شود.
- تاریخچه در `localStorage` دستگاه ذخیره می‌شود.
- اطلاعات کتابخانه به سرور ارسال نمی‌شود.
- هنگام استفاده از اسکنر، تصویر دوربین در صفحه مرورگر پردازش می‌شود.
- پاک کردن داده‌های سایت از تنظیمات مرورگر، کتابخانه محلی را هم حذف می‌کند.

</div>

<h2 align="right">فناوری‌ها</h2>

<div align="center">
  <img src="https://img.shields.io/badge/React-19-20232a?style=flat-square&logo=react" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Glisse-Liquid%20Glass-6954b8?style=flat-square" alt="Glisse" />
  <img src="https://img.shields.io/badge/Vite-6-646cff?style=flat-square&logo=vite" alt="Vite" />
  <img src="https://img.shields.io/badge/PWA-Ready-5a3fbb?style=flat-square" alt="PWA" />
</div>

<div dir="rtl">

- رابط و کامپوننت‌های شیشه‌ای: [Glisse](https://github.com/0kzh/glisse)
- ساخت تصویر QR: [`qrcode`](https://www.npmjs.com/package/qrcode)
- خواندن کد از دوربین: [`@zxing/browser`](https://www.npmjs.com/package/@zxing/browser)
- آیکون‌ها: [Lucide](https://lucide.dev/)

</div>

---

<div align="center">
  <sub>SnapQR · نسخه ۱٫۲٫۰ · مجوز MIT</sub>
</div>
