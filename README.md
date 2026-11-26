
<div align="center">

# SOIL MINI COOKING

### Full-Stack E-Commerce & Business Management Platform

A bilingual digital commerce experience, designed and developed for a commercial client.

<br>

[![VISIT LIVE WEBSITE](https://img.shields.io/badge/VISIT_LIVE_WEBSITE-SOILMINICOOKING.COM-D74772?style=for-the-badge&logo=googlechrome&logoColor=white)](https://soilminicooking.com/)

**[www.soilminicooking.com](https://soilminicooking.com/)**

![Status](https://img.shields.io/badge/Status-Live_Production-2EA44F?style=flat-square)
![Project](https://img.shields.io/badge/Project-Commercial_Client-222222?style=flat-square)
![Source](https://img.shields.io/badge/Source_Code-Private-555555?style=flat-square)

<br>

![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square&logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-PDO-003B57?style=flat-square&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-3D-222222?style=flat-square&logo=threedotjs&logoColor=white)
![SMTP](https://img.shields.io/badge/SMTP-PHPMailer-D74772?style=flat-square)
![OAuth](https://img.shields.io/badge/Google-OAuth_2.0-4285F4?style=flat-square&logo=google&logoColor=white)

<br>

[Customer Experience](#01--customer-storefront) ·
[Admin Workspace](#02--admin-workspace) ·
[Technology Stack](#03--technology-stack) ·
[Engineering](#04--engineering)

<br>

<a href="https://soilminicooking.com/">
  <img src="screenshots/01-home.png" alt="Soil Mini Cooking Live Website" width="100%" />
</a>

<sub>Click the preview to explore the live website.</sub>

</div>

---

## Overview

**Soil Mini Cooking** is a production e-commerce platform developed for a business specializing in miniature cookware, kitchen accessories and home essentials.

The platform brings together a responsive bilingual storefront, centralized business management, customer communication, secure authentication and automated order notifications within a single integrated system.

| Project | Details |
| :--- | :--- |
| Live Website | [soilminicooking.com](https://soilminicooking.com/) |
| Project Type | Commercial Client Project |
| Development | Full-Stack Web Application |
| Languages | English & Bengali |
| Architecture | Custom MVC |
| Source Code | Private & Proprietary |

---

## 01 · Customer Storefront

A responsive shopping experience focused on product discovery, intuitive navigation and simplified purchasing.

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/02-categories.png" alt="Category Discovery" width="100%" />
      <br>
      <b>Category Discovery</b>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/04-contact.png" alt="Contact and Support" width="100%" />
      <br>
      <b>Contact & Support</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/03-shop.png" alt="Product Catalog" width="100%" />
      <br>
      <b>Product Catalog</b>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/05-customer-chat.png" alt="Customer Messaging" width="100%" />
      <br>
      <b>Customer Messaging</b>
    </td>
  </tr>
</table>

### Key Features

- Responsive desktop, tablet and mobile interface
- Product search and category-based filtering
- Shopping cart and structured checkout
- Customer accounts and Google authentication
- Cash on delivery and manual bKash verification
- Order history and downloadable PDF receipts
- Integrated customer support messaging
- English and Bengali language switching
- Service worker and offline fallback

<div align="center">

[![Explore Storefront](https://img.shields.io/badge/Explore_Storefront-Visit_Website-D74772?style=for-the-badge)](https://soilminicooking.com/)

</div>

---

## 02 · Admin Workspace

A centralized administrative environment for managing products, inventory, orders, payments, website content and customer communication.

<table width="100%">
  <tr>
    <td colspan="2" align="center">
      <img src="screenshots/06-admin-overview.png" alt="Admin Dashboard Overview" width="100%" />
      <br>
      <b>Dashboard & Business Overview</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/07-admin-products.png" alt="Product Management" width="100%" />
      <br>
      <b>Product Management</b>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/08-admin-categories.png" alt="Category Management" width="100%" />
      <br>
      <b>Category Management</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/09-admin-content.png" alt="Content Management" width="100%" />
      <br>
      <b>Dynamic Content Management</b>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/10-admin-support.png" alt="Customer Support Inbox" width="100%" />
      <br>
      <b>Customer Support Inbox</b>
    </td>
  </tr>
</table>

### Management Modules

| Module | Functionality |
| :--- | :--- |
| Dashboard | Business overview and order monitoring |
| Products | Product creation, pricing and inventory |
| Categories | Product classification and organization |
| Orders | Order tracking and status management |
| Payments | Payment-proof review and verification |
| Content | Dynamic bilingual website content |
| Support | Customer conversations and attachments |
| Team | Administrative account management |
| Security | Authentication and access control |

> The administrative workspace is restricted to authorized business personnel.

---

## 03 · Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | PHP 8.2+ |
| Database | SQLite, PDO |
| Architecture | MVC, Repository & Service layers |
| Authentication | PHP Sessions, Google OAuth 2.0, OpenID Connect |
| Email Service | PHPMailer, TLS SMTP |
| PDF Generation | pdf-lib |
| Visual Experience | Three.js, CSS animations |
| UI/UX | Glassmorphism, responsive layouts, pastel design system |
| Web Capabilities | Service Worker, Offline Fallback |
| Dependency Management | Composer |
| Version Control | Git & GitHub |

---

## 04 · Engineering

### System Architecture

The application follows a modular MVC architecture, separating presentation, request handling, business logic and database operations.

```mermaid
flowchart TD
    A[Customer Storefront] --> C[Application Router]
    B[Admin Workspace] --> C
    C --> D[Controllers]
    D --> E[Service Layer]
    E --> F[Repository Layer]
    F --> G[(SQLite Database)]
    E --> H[Authentication]
    E --> I[Customer Messaging]
    E --> J[Payment Verification]
    E --> K[Notification Queue]
    K --> L[Background Worker]
    L --> M[SMTP Email Service]
```

This separation improves maintainability, code reusability and independent management of business modules.

### Custom Live Chat

Instead of relying on an external messaging service, a custom database-backed customer support system was implemented using PHP, JavaScript and SQLite.

```mermaid
flowchart LR
    A[Customer Widget] <--> B[PHP Chat Endpoints]
    B <--> C[(SQLite)]
    C <--> D[Admin Support Inbox]
```

- Automatic JSON polling every 15 seconds
- Guest and authenticated customer sessions
- Online and offline availability controls
- Seven-day customer conversation access
- Persistent administrative archives
- Private image, video and PDF attachments
- Authorized attachment downloads

The system enables direct human-to-human communication without requiring a third-party chat platform or AI service.

### Authentication & Security

Security mechanisms are integrated across both customer and administrative workflows.

| Mechanism | Implementation |
| :--- | :--- |
| Password Protection | Secure password hashing |
| Request Security | CSRF token validation |
| Database Security | PDO prepared statements |
| Session Security | Session regeneration and protected cookies |
| Access Control | Protected admin routes and owner-level controls |
| Login Protection | Authentication throttling |
| Google Authentication | OAuth 2.0, state, nonce and PKCE |
| File Security | MIME validation and private storage |
| Configuration | Separation of credentials from source code |

Google authentication additionally includes ID-token signature and claim validation.

### SMTP & Automated Notifications

To avoid delaying checkout with synchronous email delivery, order notifications are processed through a database-backed outbox and a separate background worker.

```mermaid
flowchart LR
    A[Order Placed] --> B[Notification Outbox]
    B --> C[PHP CLI Worker]
    C --> D[PHPMailer]
    D --> E[TLS SMTP]
    E --> F[Admin Email]
```

- Transaction-based notification queuing
- Asynchronous email processing
- Exponential-backoff retry mechanism
- Worker locking to prevent overlapping execution
- Protected administrative order links

This approach separates email delivery from the customer checkout workflow and improves resilience against temporary SMTP failures.

### Payment Verification

A structured payment workflow supports cash on delivery and manual bKash payment verification.

Customers submit payment evidence, which authorized administrators review before confirming payment.

### Dynamic Bilingual Content

English and Bengali website content can be managed directly through the admin workspace without modifying the application source code.

### Responsive UI & Application Resilience

A consistent visual experience is maintained through reusable interface components, adaptive layouts, lightweight animations and offline fallback functionality.

---

## 05 · Project Highlights

| Area | Implementation |
| :--- | :--- |
| E-Commerce | Complete customer shopping workflow |
| Administration | Centralized business management |
| Communication | Custom customer-to-admin messaging |
| Automation | Asynchronous SMTP notifications |
| Localization | English and Bengali support |
| Security | Multi-layer authentication and access controls |
| Architecture | Modular MVC with repository and service layers |
| Design | Responsive, modern visual experience |

---

## 06 · Project Access & Confidentiality

This repository serves exclusively as a **public project showcase and technical case study**.

The production application was developed for a commercial client. Its proprietary source code, internal configuration, credentials and customer records are maintained separately and are not publicly distributed.

Administrative access is restricted to authorized personnel. Screenshots and technical documentation are intended for professional demonstration, subject to client authorization.

To experience the application, visit the live production website.

---

<div align="center">

## Experience Soil Mini Cooking

<a href="https://soilminicooking.com/">
  <img src="screenshots/01-home.png" alt="Explore Soil Mini Cooking" width="80%" />
</a>

<br><br>

[![VISIT LIVE WEBSITE](https://img.shields.io/badge/VISIT_LIVE_WEBSITE-SOILMINICOOKING.COM-D74772?style=for-the-badge&logo=googlechrome&logoColor=white)](https://soilminicooking.com/)

<br>

**Designed. Developed. Delivered.**

Commercial Client Project · Live Production · Private Source Code

Developed by **Arafat Rahman Lisan**

[GitHub Profile](https://github.com/arafat-rahman-lisan)

</div>
