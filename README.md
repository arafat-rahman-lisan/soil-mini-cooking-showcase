<div align="center">

# Soil Mini Cooking

**A bilingual, full-stack e-commerce platform built for a commercial client.**

![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square&logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-PDO-003B57?style=flat-square&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-3D-222222?style=flat-square&logo=threedotjs&logoColor=white)
![SMTP](https://img.shields.io/badge/SMTP-PHPMailer-D74772?style=flat-square)

[Live storefront](https://soilminicooking.com/) · [User experience](#01--customer-storefront) · [Admin workspace](#02--admin-workspace) · [Engineering](#03--engineering)

<img src="screenshots/01-home.png" alt="Soil Mini Cooking storefront home" width="100%" />

</div>

## Overview

A custom online store for miniature cookware, kitchen accessories and home essentials. The platform combines a responsive English/Bangla storefront with an independent administration workspace for managing the entire shopping experience.

## 01 · Customer storefront

Browse, search and filter products, manage a cart, check out, view orders, access PDF receipts and contact the shop directly. Supports cash on delivery and manual bKash payment-proof submission.

<table width="100%">
  <tr>
    <td width="50%" align="center"><img src="screenshots/02-categories.png" alt="Storefront categories" width="100%" /><br/><b>Category discovery</b></td>
    <td width="50%" align="center"><img src="screenshots/04-contact.png" alt="Contact and support" width="100%" /><br/><b>Contact &amp; support</b></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><img src="screenshots/03-shop.png" alt="Complete product catalog" width="300" /><br/><b>Product catalog</b></td>
    <td width="50%" align="center" valign="top"><img src="screenshots/05-customer-chat.png" alt="Customer chat widget" width="300" /><br/><b>Customer messaging widget</b></td>
  </tr>
</table>

## 02 · Admin workspace

Manage inventory, prices, stock, categories, orders, payment verification, bilingual website content, account security and customer support from one dashboard.

<table width="100%">
  <tr><td colspan="2" align="center"><img src="screenshots/06-admin-overview.png" alt="Admin overview and recent orders" width="100%" /><br/><b>Dashboard &amp; order overview</b></td></tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/07-admin-products.png" alt="Product management" width="100%" /><br/><b>Product management</b></td>
    <td width="50%" align="center"><img src="screenshots/08-admin-categories.png" alt="Category management" width="100%" /><br/><b>Category management</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/09-admin-content.png" alt="Bilingual content editor" width="100%" /><br/><b>Content management</b></td>
    <td width="50%" align="center"><img src="screenshots/10-admin-support.png" alt="Admin support inbox" width="100%" /><br/><b>Customer support inbox</b></td>
  </tr>
</table>

## 03 · Engineering

| Layer | Technology / approach |
| :--- | :--- |
| Frontend | HTML5, CSS3, Vanilla JavaScript, optional Three.js |
| Backend | PHP 8.2+, custom MVC architecture |
| Database | SQLite, PDO, prepared statements |
| Authentication | PHP sessions, password hashing, optional Google OAuth 2.0 / OpenID Connect |
| Integrations | PHPMailer SMTP, pdf-lib, manual bKash verification |
| UI/UX | Responsive glassmorphism, pastel palette, English/Bangla localization |

### Custom live chat

Built a lightweight, database-backed **human-to-human support system**, without an external chat service or AI model.

```text
Customer widget → PHP chat endpoints → SQLite → Admin inbox
       ↑              JSON polling (15s)          │
       └────────────────── Replies ───────────────┘
```

- Guest and authenticated customer sessions, with seven-day customer access and persistent admin archives.
- Online/offline controls, text messages, private image/video/PDF uploads (up to 50 MB per file), and authorized attachment downloads.

### Authentication & security

- Separate customer/admin access; admin routes protected by authentication middleware, with owner-level controls.
- Hashed passwords, session ID regeneration, HttpOnly/SameSite cookies and Secure cookies over HTTPS.
- CSRF tokens on POST routes, login throttling and PDO prepared statements.
- Google OAuth state, nonce, PKCE and ID-token signature/claim validation; MIME-checked uploads stored privately with access checks.

### SMTP & order notifications

```text
Order placed → SQLite notification outbox → PHP CLI worker
                                               ↓
                                    PHPMailer → TLS SMTP → Admin email
```

Order alerts are queued within the order transaction and sent asynchronously by a separate worker. Failed deliveries use exponential-backoff retries; a worker lock prevents overlapping runs. Emails direct administrators to the protected order page rather than exposing customer records.

## 04 · Run locally

Requires **PHP 8.2+** with the extensions listed in [deployment notes](docs/DEPLOYMENT.md). PHP is not bundled.

1. Clone the private repository and enter the project folder.
2. Run `START-WEBSITE.bat` on Windows to launch the local server.
3. Run `CREATE-LOCAL-ADMIN.bat` to create your own administrator credentials, then visit `/admin/login` on the local server.

Google authentication and SMTP are disabled until privately configured. For SMTP, run `composer install`, configure `config/notifications.local.php` using the supplied example, and schedule `php scripts/send-notifications.php`. Use fictional data and do not make real payments in the demo.

<details>
<summary><b>Project structure</b></summary>

```text
app/          MVC controllers, services, repositories
config/       Configuration and localization
database/   SQL schema and sanitized catalog fixture
public/       Web root, styles, scripts and image assets
routes/       Application routes
scripts/      Setup, validation and notification worker
views/        Customer and admin templates
storage/      Local runtime data (ignored by Git)
screenshots/  UI showcase
```

</details>

---

<div align="center">

**Commercial client project · Private repository**

This development edition excludes production credentials and customer records. Screenshots are from the original storefront and admin interface; sensitive details are redacted. Source code and brand assets must not be redistributed without client authorization.

</div>
