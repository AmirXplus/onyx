
<div align="center">

# 🖤 ONYX Bazaar

**Premium Telegram Services & Digital Marketplace**

A single-page digital storefront focused on Telegram-related services and online orders.

بازار دیجیتال ONYX؛ ارائه‌دهنده خدمات دیجیتال و سرویس‌های مرتبط با تلگرام

[![Website](https://img.shields.io/badge/Website-Visit-8A2BE2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://onyxbazaar.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/AmirXplus/onyx)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[🇺🇸 English](#-english) · [🇮🇷 فارسی](#-فارسی)

</div>

---

## 🇺🇸 English

## 📌 About

**ONYX Bazaar** is a digital marketplace designed to present Telegram-related services and online products through a single-page storefront.

The interface combines service listings, shop information, order selection, payment instructions, and receipt submission into one frontend experience.

The project is implemented primarily in a single HTML file, with its styling and JavaScript logic embedded in the page.

🌐 **Live Website:** https://onyxbazaar.netlify.app/

## ✨ Features

- 💎 Premium Telegram service listings
- ⭐ Telegram Stars packages
- 📦 Digital service catalog
- 🧭 Single-page navigation
- 🏪 Dedicated shop information section
- 🧾 Order selection and order details
- 🖼️ Receipt image selection and preview
- 📤 Receipt submission through an external service
- 📩 Telegram-based administrator communication
- 📱 Responsive layout
- 🔔 Interactive notifications
- 📋 Copy-to-clipboard functionality

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Main page structure |
| CSS3 | Layout and visual design |
| JavaScript | Navigation and interactions |
| Font Awesome | Icons |
| Cloudflare Worker | External receipt submission endpoint |
| Telegram | Administrator communication |
| Git | Version control |

## 📂 Project Structure

```text
onyx/
├── Logo.png
├── index.html
├── README.md
└── LICENSE
```

### 📄 Main Files

| File | Description |
|---|---|
| `index.html` | Main application, interface, styling, and JavaScript |
| `Logo.png` | Shop logo |
| `README.md` | Project documentation |
| `LICENSE` | MIT License |

## 🧩 How It Works

### 1. Storefront Interface

The website provides a central interface for browsing available digital services.

The main interface includes service listings and a separate shop information section.

### 2. Service Selection

Users can review available service entries and select the item they are interested in.

The selected service is used to prepare the order information.

### 3. Order and Payment Information

The order interface provides fields for:

- Selected service
- Order description
- Reference information
- Receipt image selection
- Image preview

### 4. Receipt Submission

The frontend prepares the order information and selected receipt image.

It then sends the submitted form data to an external service endpoint.

The integration is designed to forward order information to the administrator through Telegram.

> The receipt submission workflow depends on the availability and configuration of the external endpoint.

### 5. Notifications

The interface uses on-page notifications to communicate successful actions, errors, and submission status.

## 🚀 Getting Started

### Requirements

- A modern web browser
- Git (recommended)
- A code editor
- Internet connection for external resources and integrations

### 1. Clone the Repository

```bash
git clone https://github.com/AmirXplus/onyx.git
```

### 2. Enter the Project Directory

```bash
cd onyx
```

### 3. Run the Website

Open `index.html` directly in your browser.

For local preview through a development server:

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000
```

## 💻 Platform Setup

### 🪟 Windows

Install Git from [git-scm.com](https://git-scm.com/).

Open PowerShell:

```powershell
git clone https://github.com/AmirXplus/onyx.git
cd onyx
```

Open the project in VS Code:

```powershell
code .
```

Optional preview server:

```powershell
py -m http.server 8000
```

### 🐧 Linux

```bash
sudo apt update
sudo apt install git python3
```

```bash
git clone https://github.com/AmirXplus/onyx.git
cd onyx
python3 -m http.server 8000
```

### 🍎 macOS

```bash
xcode-select --install
```

```bash
git clone https://github.com/AmirXplus/onyx.git
cd onyx
python3 -m http.server 8000
```

### 📱 Android / Termux

```bash
pkg update && pkg upgrade
pkg install git python
```

```bash
git clone https://github.com/AmirXplus/onyx.git
cd onyx
python -m http.server 8000
```

Open:

```text
http://127.0.0.1:8000
```

## 🛠️ Development

### Editing the Interface

Most of the current application is contained in `index.html`.

The file includes:

- HTML markup
- CSS styles
- JavaScript interactions
- Service listing content
- Order submission interface

To change the appearance, locate the relevant CSS rules inside the file.

To change application behavior, review the JavaScript section near the bottom of `index.html`.

### Updating the Logo

Replace `Logo.png` with your new logo while keeping the filename unchanged.

If you use a different filename, update its references in the HTML source.

### External Integrations

The current project uses an external endpoint for receipt submission.

Before changing or deploying the integration:

- Verify that the endpoint is available.
- Keep private server credentials outside frontend code.
- Validate submitted files on the server.
- Avoid exposing sensitive payment information.
- Use HTTPS for external communication.

## 🐙 GitHub Editing

1. Open the [ONYX repository](https://github.com/AmirXplus/onyx).
2. Select `index.html`.
3. Click the pencil icon.
4. Make your changes.
5. Enter a commit message.
6. Click **Commit changes**.

## 🔄 Updating the Repository

```bash
git pull origin main
```

Upload your changes:

```bash
git add .
git commit -m "Update ONYX Bazaar"
git push origin main
```

## 🌍 Deployment

The project can be hosted on static website platforms.

### Netlify

1. Sign in to Netlify.
2. Select **Add new project**.
3. Import the GitHub repository.
4. Choose `AmirXplus/onyx`.
5. Set the publish directory to the repository root.
6. Leave the build command empty for a plain static website.
7. Deploy.

### GitHub Pages

1. Open repository Settings.
2. Select Pages.
3. Choose **Deploy from a branch**.
4. Select `main`.
5. Select the root directory.
6. Save.

### Cloudflare Pages

1. Open Cloudflare Dashboard.
2. Select Workers & Pages.
3. Create a Pages project.
4. Connect GitHub.
5. Select the repository.
6. Configure the root directory.
7. Deploy.

### Vercel

1. Sign in to Vercel.
2. Import the repository.
3. Review deployment settings.
4. Deploy.

## 🔐 Security Notes

- Do not store private credentials in frontend JavaScript.
- Keep payment configuration outside public source code.
- Never ask customers to upload complete bank card images or confidential payment credentials.
- Validate receipt uploads on the server.
- Review the external endpoint's security and access controls.
- Use HTTPS.

## 🤝 Contributing

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a branch.
3. Make your changes.
4. Commit your work.
5. Open a Pull Request.

## 📄 License

This project is licensed under the **MIT License**.

See [LICENSE](LICENSE) for details.

---

## 🇮🇷 فارسی

## 📌 درباره پروژه

**ONYX Bazaar** یک بازار دیجیتال برای معرفی و ارائه خدمات آنلاین و سرویس‌های مرتبط با تلگرام است.

این پروژه به شکل یک فروشگاه تک‌صفحه‌ای طراحی شده و بخش‌های معرفی خدمات، اطلاعات فروشگاه، ثبت سفارش، اطلاعات پرداخت و ارسال رسید را در یک رابط کاربری یکپارچه ارائه می‌کند.

در نسخه فعلی، بخش اصلی رابط کاربری، استایل‌ها و منطق JavaScript داخل یک فایل HTML قرار دارند.

🌐 **وب‌سایت:** https://onyxbazaar.netlify.app/

## ✨ امکانات

- 💎 نمایش خدمات پریمیوم تلگرام
- ⭐ معرفی بسته‌های Telegram Stars
- 📦 کاتالوگ خدمات دیجیتال
- 🧭 ناوبری تک‌صفحه‌ای
- 🏪 بخش معرفی فروشگاه
- 🧾 انتخاب خدمت و ثبت اطلاعات سفارش
- 🖼️ انتخاب و پیش‌نمایش تصویر رسید
- 📤 ارسال رسید از طریق سرویس خارجی
- 📩 ارتباط با ادمین از طریق تلگرام
- 📱 طراحی واکنش‌گرا
- 🔔 اعلان‌های تعاملی
- 📋 قابلیت کپی اطلاعات

## 🧰 فناوری‌های استفاده‌شده

| فناوری | کاربرد |
|---|---|
| HTML5 | ساختار اصلی صفحه |
| CSS3 | طراحی و ظاهر رابط کاربری |
| JavaScript | ناوبری و تعاملات |
| Font Awesome | آیکون‌ها |
| Cloudflare Worker | سرویس خارجی ارسال رسید |
| Telegram | ارتباط با ادمین |
| Git | مدیریت نسخه‌ها |

## 📂 ساختار پروژه

```text
onyx/
├── Logo.png
├── index.html
├── README.md
└── LICENSE
```

### 📄 معرفی فایل‌های اصلی

| فایل | توضیحات |
|---|---|
| `index.html` | صفحه اصلی، رابط کاربری، استایل‌ها و منطق JavaScript |
| `Logo.png` | لوگوی فروشگاه |
| `README.md` | مستندات پروژه |
| `LICENSE` | مجوز MIT |

## 🧩 نحوه عملکرد

### ۱. رابط فروشگاه

وب‌سایت یک رابط مرکزی برای مشاهده خدمات دیجیتال ارائه می‌دهد.

این رابط شامل فهرست خدمات و بخش جداگانه اطلاعات فروشگاه است.

### ۲. انتخاب خدمات

کاربر می‌تواند خدمات موجود را بررسی و گزینه موردنظر را انتخاب کند.

خدمت انتخاب‌شده برای آماده‌سازی اطلاعات سفارش استفاده می‌شود.

### ۳. اطلاعات سفارش و پرداخت

بخش سفارش امکانات زیر را دارد:

- نمایش خدمت انتخاب‌شده
- توضیحات سفارش
- اطلاعات پیگیری
- انتخاب تصویر رسید
- پیش‌نمایش تصویر

### ۴. ارسال رسید

فرانت‌اند اطلاعات سفارش و تصویر انتخاب‌شده را آماده می‌کند.

سپس داده‌های فرم را به یک سرویس خارجی ارسال می‌کند.

این اتصال برای انتقال اطلاعات سفارش به ادمین از طریق تلگرام طراحی شده است.

> عملکرد این بخش به در دسترس بودن و تنظیم صحیح سرویس خارجی وابسته است.

### ۵. اعلان‌ها

رابط کاربری از اعلان‌های داخلی برای نمایش موفقیت عملیات، خطاها و وضعیت ارسال استفاده می‌کند.

## 🚀 راه‌اندازی پروژه

### پیش‌نیازها

- مرورگر به‌روز
- Git (پیشنهاد می‌شود)
- ویرایشگر کد
- اینترنت برای منابع و ارتباطات خارجی

### ۱. دریافت مخزن

```bash
git clone https://github.com/AmirXplus/onyx.git
```

### ۲. ورود به پوشه پروژه

```bash
cd onyx
```

### ۳. اجرای وب‌سایت

فایل `index.html` را مستقیماً با مرورگر باز کنید.

برای پیش‌نمایش با سرور محلی:

```bash
python -m http.server 8000
```

سپس وارد آدرس زیر شوید:

```text
http://localhost:8000
```

## 💻 راه‌اندازی در سیستم‌عامل‌ها

### 🪟 ویندوز

Git را از [git-scm.com](https://git-scm.com/) نصب کنید.

PowerShell را باز کنید:

```powershell
git clone https://github.com/AmirXplus/onyx.git
cd onyx
```

بازکردن در VS Code:

```powershell
code .
```

اجرای سرور اختیاری:

```powershell
py -m http.server 8000
```

### 🐧 لینوکس

```bash
sudo apt update
sudo apt install git python3
```

```bash
git clone https://github.com/AmirXplus/onyx.git
cd onyx
python3 -m http.server 8000
```

### 🍎 مک

```bash
xcode-select --install
```

```bash
git clone https://github.com/AmirXplus/onyx.git
cd onyx
python3 -m http.server 8000
```

### 📱 اندروید / ترموکس

```bash
pkg update && pkg upgrade
pkg install git python
```

```bash
git clone https://github.com/AmirXplus/onyx.git
cd onyx
python -m http.server 8000
```

در مرورگر گوشی باز کنید:

```text
http://127.0.0.1:8000
```

## 🛠️ توسعه پروژه

### ویرایش رابط کاربری

بخش عمده برنامه فعلی داخل فایل `index.html` قرار دارد.

این فایل شامل موارد زیر است:

- ساختار HTML
- استایل‌های CSS
- تعاملات JavaScript
- محتوای خدمات
- رابط ثبت سفارش

برای تغییر ظاهر، قوانین CSS مرتبط را در فایل پیدا کنید.

برای تغییر عملکرد، بخش JavaScript در قسمت‌های انتهایی `index.html` را بررسی کنید.

### تغییر لوگو

فایل `Logo.png` را با لوگوی جدید جایگزین کنید و نام فایل را ثابت نگه دارید.

در صورت تغییر نام، مسیرهای استفاده‌شده در HTML را نیز اصلاح کنید.

### ارتباطات خارجی

پروژه فعلی برای ارسال رسید از یک سرویس خارجی استفاده می‌کند.

قبل از تغییر یا انتشار این بخش:

- در دسترس بودن سرویس را بررسی کنید.
- اطلاعات محرمانه سرور را داخل JavaScript عمومی قرار ندهید.
- فایل‌های ارسالی را در سمت سرور اعتبارسنجی کنید.
- اطلاعات حساس پرداخت را افشا نکنید.
- از HTTPS استفاده کنید.

## 🐙 ویرایش در GitHub

۱. وارد [مخزن ONYX](https://github.com/AmirXplus/onyx) شوید.

۲. فایل `index.html` را انتخاب کنید.

۳. روی آیکون مداد کلیک کنید.

۴. تغییرات را اعمال کنید.

۵. پیام Commit بنویسید.

۶. روی **Commit changes** کلیک کنید.

## 🔄 به‌روزرسانی مخزن

```bash
git pull origin main
```

ارسال تغییرات:

```bash
git add .
git commit -m "Update ONYX Bazaar"
git push origin main
```

## 🌍 انتشار پروژه

این پروژه قابلیت انتشار روی سرویس‌های میزبانی استاتیک را دارد.

### Netlify

۱. وارد Netlify شوید.

۲. گزینه Add new project را انتخاب کنید.

۳. مخزن GitHub را Import کنید.

۴. مخزن `AmirXplus/onyx` را انتخاب کنید.

۵. پوشه انتشار را روی Root مخزن قرار دهید.

۶. برای سایت استاتیک ساده، Build Command را خالی بگذارید.

۷. پروژه را منتشر کنید.

### GitHub Pages

۱. وارد Settings مخزن شوید.

۲. گزینه Pages را انتخاب کنید.

۳. گزینه **Deploy from a branch** را انتخاب کنید.

۴. Branch را روی `main` قرار دهید.

۵. پوشه Root را انتخاب کنید.

۶. تنظیمات را ذخیره کنید.

### Cloudflare Pages

۱. وارد Cloudflare Dashboard شوید.

۲. بخش Workers & Pages را باز کنید.

۳. یک پروژه Pages بسازید.

۴. GitHub را متصل کنید.

۵. مخزن را انتخاب کنید.

۶. پوشه اصلی را تنظیم کنید.

۷. پروژه را منتشر کنید.

### Vercel

۱. وارد Vercel شوید.

۲. مخزن را Import کنید.

۳. تنظیمات انتشار را بررسی کنید.

۴. پروژه را Deploy کنید.

## 🔐 نکات امنیتی

- اطلاعات محرمانه را در JavaScript عمومی قرار ندهید.
- تنظیمات پرداخت را از سورس عمومی خارج کنید.
- از کاربران تصویر کامل کارت بانکی یا اطلاعات محرمانه پرداخت درخواست نکنید.
- رسیدهای ارسالی را در سمت سرور اعتبارسنجی کنید.
- امنیت سرویس خارجی و سطح دسترسی آن را بررسی کنید.
- از HTTPS استفاده کنید.

## 🤝 مشارکت

از پیشنهادها و بهبودهای پروژه استقبال می‌شود.

۱. مخزن را Fork کنید.

۲. یک Branch بسازید.

۳. تغییرات را اعمال کنید.

۴. Commit کنید.

۵. Pull Request ارسال کنید.

## 📄 مجوز

این پروژه تحت مجوز **MIT** منتشر شده است.

برای جزئیات بیشتر فایل [LICENSE](LICENSE) را مطالعه کنید.
