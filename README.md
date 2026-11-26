<p align="center"><img src="assets/banner.svg" alt="GenStro — Nearby stores. Delivered. — hyperlocal grocery marketplace" width="100%"/></p>
<p align="center"><img src="https://img.shields.io/badge/status-in_development-f59e0b?style=flat-square" alt="status"/> <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/> <img src="https://img.shields.io/badge/source-private-555?style=flat-square&logo=github" alt="source private"/> <img src="https://img.shields.io/badge/by-Wushang_Labs-111?style=flat-square" alt="Wushang Labs"/></p>
---

## ✨ Overview

GenStro connects customers with nearby kirana stores and local retailers. The customer app covers the full commerce journey — location onboarding, OTP login, store discovery, catalogues, cart, coupons, scheduled delivery slots, COD checkout, live order tracking, ratings and support — backed by **trusted server-side pricing, inventory and order logic** in Cloud Functions.

> **Status:** working customer V1 with a tested COD backend. Online payments and production merchant data are planned.

## 🚀 Features

<table>
<tr>
<td width="50%" valign="top"><h3>📍 Location onboarding</h3>Permission flow, manual search, map confirmation, saved addresses</td>
<td width="50%" valign="top"><h3>🔐 OTP login</h3>Phone auth with resend countdown and autofill</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🏪 Store discovery</h3>Serviceable stores via geohash bounds + exact radius checks</td>
<td width="50%" valign="top"><h3>🛒 Single-store cart</h3>Variants, coupons, minimum order, cart replacement prompt</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🗓️ Scheduled delivery</h3>Delivery slots and COD checkout</td>
<td width="50%" valign="top"><h3>📦 Order tracking</h3>Status timeline, cancellation, reorder, ratings</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🔔 Notifications</h3>In-app centre and push preferences</td>
<td width="50%" valign="top"><h3>🎧 Support</h3>FAQ, tickets and full account deletion</td>
</tr>
</table>

## 📱 Screenshots

<p align="center">
  <img src="assets/screens/01.jpg" width="200" alt="GenStro screenshot 1"/>
</p>

## 🧱 Tech stack

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"/>
  <img src="https://img.shields.io/badge/Riverpod-0553B1?style=for-the-badge" alt="Riverpod"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/Cloud_Functions-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Cloud Functions"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Google Maps"/>
  <img src="https://img.shields.io/badge/App_Check-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="App Check"/>
</p>

## 🏗️ Architecture

<p align="center"><img src="assets/architecture.svg" alt="GenStro architecture diagram" width="100%"/></p>

## 🔍 Engineering highlights

- **Server-authoritative commerce**: prices, stock reservations, coupons and order transitions run in Cloud Functions — clients cannot write totals, inventory or payment fields
- Backend tested against **stock races, request idempotency**, changed prices, coupon counters and cancellation/restoration
- Firestore rule tests for cross-account reads and privilege escalation
- **35 automated tests** across app, pricing, emulator transactions and security rules
- Clean architecture: typed null-safe models, money in integer paise, Firebase calls only inside repositories
- Isolated demo mode with encrypted local storage for safe testing without real orders

## 🔒 About this repository

This is a **product showcase**. The source code, credentials and signing keys are private. Happy to walk through the architecture and code in an interview — reach out below.

---

<p align="center">
  Designed & built by <a href="https://github.com/theajay17"><b>Ajay Kumar Saw</b></a> · Wushang Labs<br/><br/>
  <a href="https://www.linkedin.com/in/ajay-kumar-saw-775aa832a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:sawajay303@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://play.google.com/store/apps/dev?id=4822433550844528613"><img src="https://img.shields.io/badge/All_apps-Google_Play-34A853?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play"/></a>
</p>
