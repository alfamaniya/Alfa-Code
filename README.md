<div dir="rtl">

# Editor2

Editor2 یک محیط ویرایشگر HTML، CSS و JavaScript در مرورگر است. این پروژه دو موتور ویرایشگر Monaco و CodeMirror را ارائه می‌دهد و تغییرات نوشته‌شده را با تأخیر کوتاه در یک پنجره پیش‌نمایش زنده نمایش می‌دهد.

## ویژگی‌ها

- ویرایش جداگانه برای فایل‌های HTML، CSS و JavaScript
- جابه‌جایی بین موتورهای **Monaco** و **CodeMirror**
- پیش‌نمایش زنده در `iframe` پس از توقف تایپ برای ۴۰۰ میلی‌ثانیه
- ذخیره خودکار در `localStorage` مرورگر
- نمایش وضعیت ذخیره‌سازی در نوار بالای صفحه
- اجرای مجدد کد JavaScript هنگام به‌روزرسانی پیش‌نمایش
- طراحی کامل‌صفحه و واکنش‌گرا برای صفحه‌نمایش‌های کوچک
- بارگذاری کتابخانه‌ها به‌صورت محلی از پوشه `vendor`

## اجرای پروژه

پروژه فاقد وابستگی‌های سروری است و می‌تواند توسط یک سرور ساده فایل‌های ایستا اجرا شود.

### روش ۱: اجرای با Python

```bash
python -m http.server 8080
```

سپس آدرس زیر را در مرورگر باز کنید:

```text
http://localhost:8080
```

### روش ۲: اجرای با Node.js

در صورت نصب داشتن بسته `serve`:

```bash
npx serve .
```

این برنامه شامل ماژول‌های JavaScript است؛ در نتیجه آن را با کلیک مستقیم روی `index.html` یا با روش `file://` اجرا نکنید.

## ساخت فایل‌های ویرایشگر

فایل‌های از پیش ساخته‌شده در پوشه `vendor` قرار دارند و معمولاً نیازی به ساخت دوباره ندارند. برای به‌روزرسانی وابستگی‌ها یا بازتولید خروجی‌ها، ابتدا وابستگی‌های هر موتور را نصب و سپس بسته CodeMirror را بسازید:

```bash
cd monaco
npm install

cd ../codemirror
npm install
npm run build
```

اسکریپت [codemirror/build.mjs](codemirror/build.mjs) خروجی CodeMirror را در `vendor/codemirror.js` می‌سازد و فایل‌های Monaco را از `monaco/node_modules/monaco-editor/min/vs` به `vendor/monaco/vs` کپی می‌کند.

## نحوه استفاده

1. فایل HTML، CSS یا JavaScript را از تب‌های بالای قسمت ویرایشگر انتخاب کنید.
2. کد را با Monaco یا CodeMirror بنویسید.
3. پیش‌نمایش سمت راست به‌صورت خودکار و در چند لحظه به‌روزرسانی می‌شود.
4. از دکمه‌های **Monaco** و **CodeMirror** برای تغییر موتور ویرایشگر استفاده کنید.
5. تغییرات یک ثانیه پس از توقف تایپ به‌طور خودکار در مرورگر ذخیره می‌شوند.

## ذخیره‌سازی

محتویای سه تب در `localStorage` و با کلید زیر نگهداری می‌شود:

```text
editor2-project-v1
```

داده‌های ذخیره‌شده فقط در مرورگر فعلی و دامنه پروژه قابل دسترسی هستند و هیچ اطلاعاتی به سرور ارسال نمی‌شود.

## ساختار پروژه

```text
Editor2/
├── index.html              صفحه اصلی و بارگذاری اجزای پروژه
├── app.js                  راه‌اندازی برنامه و تغییر موتور ویرایشگر
├── style.css               طراحی چیدمان اصلی
├── core/
│   ├── editor/             نمایش تب‌ها، ویرایشگر و منطق ذخیره‌سازی
│   └── live/               ساخت و به‌روزرسانی پیش‌نمایش زنده
├── codemirror/
│   ├── src/                نقطه ورود بسته‌های CodeMirror
│   ├── build.mjs           اسکریپت ساخت خروجی‌ها
│   └── package.json
├── monaco/package.json     وابستگی Monaco Editor
└── vendor/                 نسخه‌های محلی Monaco و CodeMirror
```

## مسیرهای اصلی کد

- [index.html](index.html): ساختار صفحه، نوار موتور، ناحیه ویرایشگر و پیش‌نمایش
- [app.js](app.js): بارگذاری مولفه‌ها، Monaco و مدیریت جابه‌جایی موتور
- [core/editor/editor.js](core/editor/editor.js): مدل‌های کد، تب‌ها، ذخیره‌سازی و حالت Monaco/CodeMirror
- [core/live/live.js](core/live/live.js): ترکیب HTML/CSS/JavaScript و به‌روزرسانی iframe
- [codemirror/src/codemirror-entry.js](codemirror/src/codemirror-entry.js): صادرات کتابخانه‌های موردنیاز برای ساخت بسته CodeMirror

## فناوری‌ها

- HTML و CSS
- JavaScript مدرن و ES Modules
- Monaco Editor
- CodeMirror 6
- esbuild
- LocalStorage

</div>
