# Âlâmenu — Multilingual QR Restaurant Menu & SaaS Platform

![Platform](https://img.shields.io/badge/Platform-Flutter%20(Web%20%7C%20Android%20%7C%20iOS%20Planned)-02569B?logo=flutter&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Firebase%20%26%20Supabase-FFCA28?logo=firebase&logoColor=black)
![Languages](https://img.shields.io/badge/i18n-AR%20%7C%20EN%20%7C%20TR%20(RTL%2FLTR)-success)
![Repository](https://img.shields.io/badge/Source%20Code-Private%20%2F%20Showcase%20Only-critical)

> **Note:** Âlâmenu is a commercial SaaS product whose source code is maintained in a **private repository**. This public repository serves as a **portfolio showcase**, highlighting product capabilities, UI/UX design, system architecture, and engineering decisions.

**Live Web Platform:** [https://alamenu.web.app](https://alamenu.web.app)  
**Android App:** Preparing for Google Play release (Google Play Billing integration)  
**iOS App (Apple):# Âlâmenu — Multilingual QR Restaurant Menu & SaaS Platform

![Platform](https://img.shields.io/badge/Platform-Flutter%20(Web%20%7C%20Android%20%7C%20iOS%20Planned)-02569B?logo=flutter&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Firebase%20%26%20Supabase-FFCA28?logo=firebase&logoColor=black)
![Languages](https://img.shields.io/badge/i18n-AR%20%7C%20EN%20%7C%20TR%20(RTL%2FLTR)-success)
![Repository](https://img.shields.io/badge/Source%20Code-Private%20%2F%20Showcase%20Only-critical)

> **Note:** Âlâmenu is a commercial SaaS product whose source code is maintained in a **private repository**. This public repository serves as a **portfolio showcase**, highlighting product capabilities, UI/UX design, system architecture, and engineering decisions.

**Live Web Platform:** [https://alamenu.web.app](https://alamenu.web.app)  
**Android App:** Preparing for Google Play release (Google Play Billing integration)  
**iOS App (Apple):**  App Store release scheduled immediately after the Android launch

---

## Overview

**Âlâmenu** is a multilingual, cross-platform QR digital menu and live restaurant management SaaS platform built from a single **Flutter** codebase targeting **Web**, **Android**, and **Apple iOS**. It is designed for cafés, single-branch restaurants, and multi-branch chains . Customers scan a table QR code to browse menus, place orders, and track preparation status in real time, while restaurant teams manage kitchens, cashier desks, table reservations, staff permissions, branches, and subscriptions from one unified interface.

---

## Key Features

### Customer Experience
- **Instant QR Menus:** No app installation required via responsive Flutter Web deployment.
- **Full Multilingual Support:** Seamless switching between **Arabic (RTL)**, **English (LTR)**, and **Turkish (LTR)**.
- **Live Order Tracking & Custom Notes:** Real-time preparation status updates, custom order notes, promotional discounts, and star ratings.

### Restaurant & Chain Management
- **Active Orders Dashboard:** Real-time tracking of live orders, newly added items, preparation timers, bill requests, payment methods, invoices, and order archiving.
- **Table & Reservation Management:** Organized floor/table control and host/reception booking workflows, including an optional merged cashier/reception mode for smaller venues.
- **Menu & Category Designer:** Dynamic category management, dish creation/editing, promotional discounts, and instant updates.
- **Unified Staff, Permissions & Branches:** Single tabbed workspace combining **Staff & Screen Permissions** (role-based access control and quick reception account creation) with **Branch Management** (up to 10 independent branches per account).
- **Streamlined Account & Header UX:** Consolidated header utility menu (`☰`) containing account info management, language switching, logout, and role-gated account deletion, keeping the main workspace clutter-free.
- **Business Analytics:** Sales tracking, discounts summary, and customer feedback overview.

---

## System Architecture

```text
+-----------------------------------------------------------------------+
|                   Flutter Client (Single Codebase)                    |
|   Web (alamenu.web.app)  |     Android App     |   iOS                |
|     Polar.sh Checkout    | Google Play Billing |  Apple IAP           |
+------------+-------------+----------+----------+-----------+----------+
             |                        |                      |
             v                        v                      v
+--------------------------------+   +----------------------------------+
|       Firebase Services        |   |     Supabase Edge Functions      |
|  - Hosting (Web App)           |   |  - polar-webhook                 |
|  - Authentication              |   |  - verify-google-purchase        |
|  - Cloud Firestore             |   |  - google-play-webhook           |
|  - Security Rules              |   |  - Apple IAP verification        |
+--------------------------------+   +----------------------------------+
                ^                                      |
                |       Server-Side Validation         |
                +--------------------------------------+
            (Google Cloud Pub/Sub RTDN & Play Developer API)
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Cross-Platform** | Flutter, Dart (Web, Android, & upcoming iOS), Responsive UI, RTL/LTR Localization |
| **Backend & Database** | Cloud Firestore, Firebase Auth, Firebase Hosting, Supabase Edge Functions (Deno/TypeScript) |
| **Payments & Subscriptions** | Polar.sh (Web Merchant of Record), Google Play Billing (`in_app_purchase`, `in_app_purchase_android`), Apple In-App Purchase / StoreKit (planned for iOS) |
| **Cloud & Notifications** | Google Cloud Service Accounts, Pub/Sub (Real-Time Developer Notifications — RTDN), Play Developer API |
| **Tooling** | Git, GitHub, Android Studio, VS Code |

---

## Engineering Highlights

- **Platform-Separated Billing Architecture:** Clean separation between **Polar.sh** on Web, **Google Play Billing** on Android, and planned **Apple In-App Purchase (StoreKit)** on iOS to comply with store guidelines while maintaining a single unified entitlement model across platforms.
- **Server-Side Purchase Verification:** Purchase tokens are never trusted on the client. Supabase Edge Functions verify transactions directly with the Google Play Developer API (`subscriptionsv2`), acknowledge purchases server-side, and process RTDN webhooks idempotently.
- **Anti-Duplicate Billing & Background Sync:** Unified Firestore subscription fields prevent accidental double-billing across platforms, while an app-level purchase listener handles background restoration and platform-aware subscription cancellation redirects.
- **Firestore Security Hardening:** Sensitive subscription entitlement fields are restricted to server-side writes via `firestore.rules`, while the Account Information screen performs scoped `update()` operations strictly on editable profile fields.
- **Multi-Platform Build Isolation:** Platform-specific billing imports and mobile-only onboarding flows are strictly gated (`kIsWeb` and target platform checks) to preserve clean Web, Android, and future iOS builds.

---

## Roadmap

- [x] **Web Platform Launch:** Live at [alamenu.web.app](https://alamenu.web.app) with Polar.sh subscriptions.
- [ ] **Android Release (In Progress):** Finalizing merchant verification, Google Play Billing, and Internal Testing rollout.
- [ ] **Apple iOS Release (Next):** Publishing to the Apple App Store immediately after the Android launch using the same Flutter codebase, Firestore entitlement model, and server-side purchase validation pipeline.

---

## Screenshots

*(All screenshots are sanitized with no private credentials or personal emails.)*

| Active Orders Dashboard | Staff, Permissions & Branches | Menu Designer | Subscription Plans |
| :---: | :---: | :---: | :---: |
| ![Active Orders Dashboard](assets/screenshots/active-orders.png) | ![Staff, Permissions & Branches](assets/screenshots/staff-and-branches.png) | ![Menu Designer](assets/screenshots/menu-design.png) | ![Subscription Plans](assets/screenshots/subscription-plans.png) |

---

## Author

**Abdulrahman Faozi Abdo Saif**  
Flutter & Cross-Platform Developer | Bartın, Turkey  
GitHub: [https://github.com/abdoh20-m](https://github.com/abdoh20-m)  
Live Demo: [https://alamenu.web.app](https://alamenu.web.app)

---

## License

Copyright © 2026 Abdulrahman Faozi Abdo Saif. **All Rights Reserved.**  
This repository contains documentation and visual showcases only; copying, redistributing, or commercial reuse of the brand, UI assets, or product concepts is not permitted without explicit permission.

---

## Overview

**Âlâmenu** is a multilingual, cross-platform QR digital menu and live restaurant management SaaS platform built from a single **Flutter** codebase targeting **Web**, **Android**, and **Apple iOS**. It is designed for cafés, single-branch restaurants, and multi-branch chains. Customers scan a table QR code to browse menus, place orders, and track preparation status in real time, while restaurant teams manage kitchens, cashier desks, table reservations, staff permissions, branches, and subscriptions from one unified interface.

---

## Key Features

### Customer Experience
- **Instant QR Menus:** No app installation required via responsive Flutter Web deployment.
- **Full Multilingual Support:** Seamless switching between **Arabic (RTL)**, **English (LTR)**, and **Turkish (LTR)**.
- **Live Order Tracking & Custom Notes:** Real-time preparation status updates, custom order notes, promotional discounts, and star ratings.

### Restaurant & Chain Management
- **Active Orders Dashboard:** Real-time tracking of live orders, newly added items, preparation timers, bill requests, payment methods, invoices, and order archiving.
- **Table & Reservation Management:** Organized floor/table control and host/reception booking workflows, including an optional merged cashier/reception mode for smaller venues.
- **Menu & Category Designer:** Dynamic category management, dish creation/editing, promotional discounts, and instant updates.
- **Unified Staff, Permissions & Branches:** Single tabbed workspace combining **Staff & Screen Permissions** (role-based access control and quick reception account creation) with **Branch Management** (up to 10 independent branches per account).
- **Streamlined Account & Header UX:** Consolidated header utility menu (`☰`) containing account info management, language switching, logout, and role-gated account deletion, keeping the main workspace clutter-free.
- **Business Analytics:** Sales tracking, discounts summary, and customer feedback overview.

---

## System Architecture

```text
+-----------------------------------------------------------------------+
|                   Flutter Client (Single Codebase)                    |
|   Web (alamenu.web.app)  |     Android App     |   iOS                |
|     Polar.sh Checkout    | Google Play Billing |  Apple IAP           |
+------------+-------------+----------+----------+-----------+----------+
             |                        |                      |
             v                        v                      v
+--------------------------------+   +----------------------------------+
|       Firebase Services        |   |     Supabase Edge Functions      |
|  - Hosting (Web App)           |   |  - polar-webhook                 |
|  - Authentication              |   |  - verify-google-purchase        |
|  - Cloud Firestore             |   |  - google-play-webhook           |
|  - Security Rules              |   |  - Apple IAP verification        |
+--------------------------------+   +----------------------------------+
                ^                                      |
                |       Server-Side Validation         |
                +--------------------------------------+
            (Google Cloud Pub/Sub RTDN & Play Developer API)
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Cross-Platform** | Flutter, Dart (Web, Android, & upcoming iOS), Responsive UI, RTL/LTR Localization |
| **Backend & Database** | Cloud Firestore, Firebase Auth, Firebase Hosting, Supabase Edge Functions (Deno/TypeScript) |
| **Payments & Subscriptions** | Polar.sh (Web Merchant of Record), Google Play Billing (`in_app_purchase`, `in_app_purchase_android`), Apple In-App Purchase / StoreKit (planned for iOS) |
| **Cloud & Notifications** | Google Cloud Service Accounts, Pub/Sub (Real-Time Developer Notifications — RTDN), Play Developer API |
| **Tooling** | Git, GitHub, Android Studio, VS Code |

---

## Engineering Highlights

- **Platform-Separated Billing Architecture:** Clean separation between **Polar.sh** on Web, **Google Play Billing** on Android, and planned **Apple In-App Purchase (StoreKit)** on iOS to comply with store guidelines while maintaining a single unified entitlement model across platforms.
- **Server-Side Purchase Verification:** Purchase tokens are never trusted on the client. Supabase Edge Functions verify transactions directly with the Google Play Developer API (`subscriptionsv2`), acknowledge purchases server-side, and process RTDN webhooks idempotently.
- **Anti-Duplicate Billing & Background Sync:** Unified Firestore subscription fields prevent accidental double-billing across platforms, while an app-level purchase listener handles background restoration and platform-aware subscription cancellation redirects.
- **Firestore Security Hardening:** Sensitive subscription entitlement fields are restricted to server-side writes via `firestore.rules`, while the Account Information screen performs scoped `update()` operations strictly on editable profile fields.
- **Multi-Platform Build Isolation:** Platform-specific billing imports and mobile-only onboarding flows are strictly gated (`kIsWeb` and target platform checks) to preserve clean Web, Android, and future iOS builds.

---

## Roadmap

- [x] **Web Platform Launch:** Live at [alamenu.web.app](https://alamenu.web.app) with Polar.sh subscriptions.
- [ ] **Android Release (In Progress):** Finalizing merchant verification, Google Play Billing, and Internal Testing rollout.
- [ ] **Apple iOS Release (Next):** Publishing to the Apple App Store immediately after the Android launch using the same Flutter codebase, Firestore entitlement model, and server-side purchase validation pipeline.

---

## Screenshots

*(All screenshots are sanitized with no private credentials or personal emails.)*

| Active Orders Dashboard | Staff, Permissions & Branches | Menu Designer | Subscription Plans |
| :---: | :---: | :---: | :---: |
| ![Active Orders Dashboard](assets/screenshots/active-orders.png) | ![Staff, Permissions & Branches](assets/screenshots/staff-and-branches.png) | ![Menu Designer](assets/screenshots/menu-design.png) | ![Subscription Plans](assets/screenshots/subscription-plans.png) |

---

## Author

**Abdulrahman Faozi Abdo Saif**  
Flutter & Cross-Platform Developer | Bartın, Turkey  
GitHub: [https://github.com/abdoh20-m](https://github.com/abdoh20-m)  
Live Demo: [https://alamenu.web.app](https://alamenu.web.app)

---

## License

Copyright © 2026 Abdulrahman Faozi Abdo Saif. **All Rights Reserved.**  
This repository contains documentation and visual showcases only; copying, redistributing, or commercial reuse of the brand, UI assets, or product concepts is not permitted without explicit permission.
