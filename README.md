# Jupiter POS / ERP

**A multi-branch point-of-sale and business management system for retail and wholesale companies, with a CRM and WhatsApp messages to customers.**

> This repository is a **showcase only**. The source code is private and commercial.
> For a live demo or a quote, see [Contact](#contact).

[العربية ⬇](#jupiter--منظومة-نقاط-البيع-وتخطيط-الموارد)

![WhatsApp invoices from Jupiter](screenshots/whatsapp-invoice.png)

---

## Why Jupiter?

Most shops don't need a bigger system. They need one that fits how the shop actually works, with support from the person who built it.
Jupiter was built from real day-to-day work in shops and warehouses: the cashier, the accountant and the owner each get the screens they need, in a fully Arabic (RTL) interface.

## Features

### 🛒 Sales & Purchases

- Fast point-of-sale screen with barcode support
- Cash and credit (deferred) invoices, returns, and customer/supplier discounts
- Purchases and supplier invoices
- Audit log of invoices edited or deleted after saving

### 📦 Inventory & Branches

- Multi-branch inventory with stock transfers between branches
- Reorder points and reorder lists
- Stock-taking reports and alerts for negative quantities
- Item price history

### 💵 Cash & Accounts

- Safes and cash movements, receipt vouchers and expenses
- Customer balances, account statements and customer loans
- Multi-currency support
- Employee salaries

### 🚢 Import

- Customs declarations, customs offices and shipment data

### 🤝 CRM & Collections

- Collections dashboard for customers with outstanding balances
- Customer groups and follow-up stages based on days without payment
- Payment promises, with automatic tracking of kept and broken promises
- "My tasks today" for each sales or collections employee

### 📲 WhatsApp Messages (one click, no paid subscription)

- **Sales invoice:** number, date, net total and a PDF link
- **Receipt voucher:** thank-you message, amount received and remaining balance
- **Due-date reminder** before a credit invoice is due
- **Full account statement** as a PDF link
- Sent from the shop's own WhatsApp, with the shop's name and details

### 🔐 Administration

- Role-based permissions for every screen and action
- Database backups from inside the system
- Company information and branding on invoices and messages

## Tech Stack

| Layer     | Technology                                                    |
| --------- | ------------------------------------------------------------- |
| Backend   | PHP 8, Yii2 (MVC, ActiveRecord, RBAC)                         |
| Database  | MySQL / MariaDB                                               |
| Frontend  | Bootstrap 5, jQuery, AJAX, Kartik widgets (Select2, GridView) |
| Interface | Full Arabic RTL                                               |
| Messaging | WhatsApp click-to-chat (wa.me)                                |

## Screenshots

**Collections board (CRM):** customers move between follow-up stages automatically, based on days since their last payment.

![Collections board](screenshots/crm_board.png)

| Dashboard & alerts | Point of sale |
| :---: | :---: |
| ![Dashboard](screenshots/index.png) | ![Point of sale](screenshots/sales.png) |
| **Purchase invoice** | **Stock-taking report** |
| ![Purchases](screenshots/purchases.png) | ![Inventory](screenshots/inventory.png) |
| **Receipt voucher** | **Printed receipt** |
| ![Receipt voucher](screenshots/receipt.png) | ![Printed receipt](screenshots/receipt-print.png) |
| **Customer account statement** | **Employee pay & draws** |
| ![Account statement](screenshots/client_histrans.png) | ![Salaries](screenshots/salary_general_report.png) |
| **40+ built-in reports** | **WhatsApp messages** |
| ![Reports](screenshots/reports.png) | ![WhatsApp](screenshots/whatsapp-invoice.png) |

> All screenshots use demo data only.

## Contact

Built and supported by **Ali Algmaty**, Full-Stack PHP Developer, Tripoli, Libya.

- LinkedIn: [linkedin.com/in/ali-algmaty](https://www.linkedin.com/in/ali-algmaty/)
- Email: [algmatyali@gmail.com](mailto:algmatyali@gmail.com)

---

<div dir="rtl">

# Jupiter | منظومة نقاط البيع وتخطيط الموارد

**منظومة متكاملة لإدارة المبيعات والمخازن متعددة الفروع لشركات ومحلات التجزئة والجملة، مع إدارة علاقات العملاء وإرسال الرسائل للزبائن عبر واتساب.**

> هذا المستودع **للعرض فقط**، والكود المصدري خاص وتجاري.
> للحصول على عرض تجريبي أو سعر، راجع قسم [التواصل](#للتواصل).

## لماذا Jupiter؟

أغلب المحلات لا تحتاج نظامًا أكبر، بل نظامًا يناسب طريقة عملها الفعلية، مع دعم مباشر من الشخص الذي بناه.
بُنيت Jupiter من واقع العمل اليومي في المحلات والمخازن: الكاشير والمحاسب والمدير، لكلٍّ منهم الشاشات التي يحتاجها، بواجهة عربية كاملة.

## الميزات

### 🛒 المبيعات والمشتريات

- شاشة بيع سريعة تدعم الباركود
- فواتير نقدية وآجلة، ومرتجعات، وتخفيضات للزبائن والموردين
- المشتريات وفواتير الموردين
- سجل للفواتير التي عُدّلت أو حُذفت بعد الحفظ

### 📦 المخازن والفروع

- مخازن متعددة الفروع مع التحويل بين الفروع
- حد إعادة الطلب وقوائم إعادة الطلب
- تقارير الجرد وتنبيهات الكميات السالبة
- سجل تغيّر أسعار الأصناف

### 💵 الخزائن والحسابات

- الخزائن وحركة النقدية، وإيصالات القبض، والمصروفات
- أرصدة الزبائن، وكشوف الحساب، وسلف الزبائن
- تعدد العملات
- مرتبات الموظفين

### 🚢 الاستيراد

- الإقرارات الجمركية، والمنافذ الجمركية، وبيانات الشحنات

### 🤝 إدارة علاقات العملاء والتحصيل

- لوحة تحصيل للزبائن الذين عليهم أرصدة
- مجموعات الزبائن ومراحل متابعة حسب عدد الأيام بدون سداد
- وعود الدفع، مع متابعة تلقائية للوعود المنفّذة والمنكوثة
- "مهامي اليوم" لكل موظف مبيعات أو تحصيل

### 📲 رسائل واتساب (بضغطة زر، بدون اشتراك مدفوع)

- **فاتورة البيع:** رقمها وتاريخها وصافيها ورابط PDF
- **إيصال القبض:** شكر على السداد، والمبلغ المستلم، والرصيد المتبقي
- **تذكير** قبل موعد استحقاق الفاتورة الآجلة
- **كشف حساب كامل** برابط PDF
- تُرسل من واتساب المحل نفسه، باسم المحل وبياناته

### 🔐 الإدارة

- صلاحيات حسب الأدوار لكل شاشة وكل عملية
- نسخ احتياطي لقاعدة البيانات من داخل المنظومة
- بيانات الشركة وشعارها على الفواتير والرسائل

## التقنيات

PHP 8 وYii2 وMySQL وBootstrap 5 وjQuery، بواجهة عربية كاملة من اليمين لليسار.

## لقطات الشاشة

راجع [جدول لقطات الشاشة](#screenshots) في القسم الإنجليزي أعلاه. كل الصور ببيانات تجريبية.

## للتواصل

بناء ودعم: **علي القماطي**، مطوّر برمجيات، طرابلس، ليبيا.

- LinkedIn: [linkedin.com/in/ali-algmaty](https://www.linkedin.com/in/ali-algmaty/)
- البريد الإلكتروني: [algmatyali@gmail.com](mailto:algmatyali@gmail.com)

</div>
