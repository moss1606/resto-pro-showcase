# RestoPro

POS for cafés, restaurants, pizzerias and fast food: a Windows cash register with tables, kitchen, stock and reports, plus waiter and owner apps on Android and iOS.

![RestoPro](images/cover.webp)

> **This is a showcase repository.** The source code is private. This page describes the product, how it is built and what it looks like. I can walk through the code privately on request.

## The problem

Café and restaurant owners need to sell fast at rush hour, send orders to the kitchen, follow cash and stock, and often work in Arabic and French. Most POS software is either too complex for the counter or too limited for the back office, and it stops working when the internet or the power goes down.

## The solution

RestoPro runs on the Windows PC at the counter as the master register: local SQLite database, embedded LAN server, no internet required. The sales screen keeps large targets and keyboard shortcuts for the cashier; the back office covers menu, stock, purchases, cash shifts, documents and reports. Phones and tablets connect by scanning a QR code to take orders at the table or follow the business. Version 1.4 brings the “RestoPro Luxe” design: five themes, an animated intro, and full right-to-left Arabic.

## Features

- **Fast sales screen**: Dine-in, takeaway and delivery, modifiers, half & half, discounts, hold / recall, split bill and exact cash, with F1–F12 shortcuts and 80 px touch targets.
- **Tables & kitchen**: Table plan with free, occupied, bill-requested, reserved and cleaning statuses; kitchen screen with timers, and kitchen tickets with a huge order number and REPRINT / ADDITION / VOID banners.
- **Menu & barcode quick add**: Categories, products, options and combos, each translated in Arabic, French and English. Scan an unknown barcode, then type its name and price. Label PDFs and CSV export included.
- **Stock & purchases**: Recipes deduct ingredients from stock, low-stock alerts, supplier purchase invoices and inventory value.
- **Cashier shifts & Z report**: Each cashier opens a shift; at the end, counted cash is compared with the expected amount and the over / short is shown in colour, then the handover is printed. The Z report closes the day.
- **Receipts & A4 / A5 documents**: Thermal receipts over network, USB or Bluetooth, plus invoices, quotes, delivery notes and reports in four templates, with VAT by rate, stamp duty, amount in words and QR code.
- **Dashboard & reports**: Sales of the day, orders, average ticket, sales per hour, best sellers, low stock and late orders; Excel export of shifts.
- **RestoPro Luxe design**: Five themes (Gold Noir, Ivory Luxe, Espresso, Olive Ivory, Royal Blue), Lucide icons, Inter / Cairo / Tajawal fonts; owners can change name, colours and logo. Reduce-motion supported.
- **Mobile apps on the local Wi-Fi**: Waiter app (Tables / Order / Ready) and owner app (Dashboard / Alerts) on Android and iOS, linked to the register with a QR code.
- **Data safety & licensing**: SQLite with an integrity check at every start and automatic restore, daily backups, staff PIN and roles, Ed25519 licences and a 14-day trial.

## Built with

Flutter, Dart, SQLite (Drift), Riverpod, ESC/POS printing, Embedded LAN server, Ed25519 licensing, Windows, Android, iOS.

## Screenshots

All names and figures shown are demo data.

![Pos (English)](images/pos-en.webp)

![Tables (French)](images/tables-fr.webp)

![Dashboard (French)](images/dashboard-fr.webp)

![Cash shifts (French)](images/cash-shifts-fr.webp)

## Contact

Mossadak Ammara: [portfolio](https://ammara.mossadak.workers.dev/), [LinkedIn](https://www.linkedin.com/in/mossadak-ammara-1363142ab), mossadakammara@gmail.com

Copyright (c) 2026 Mossadak Ammara. All rights reserved. See [LICENSE](LICENSE).
