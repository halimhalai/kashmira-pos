# Kashmira POS

Point of sale for retail stores, used by branch staff for selling and by head office for control.

> Source code is private (client work). This repository shows what the project does.

![POS billing screen](screenshots/pos.png)
*POS billing screen*

![Products and stock](screenshots/products-stock.png)
*Products and stock*

![Accounts: cash, UPI, card, day close](screenshots/accounts.png)
*Accounts: cash, UPI, card, day close*

![POS on a narrow screen](screenshots/pos-narrow.png)
*POS on a narrow screen*

## Stock
- Product cards with photos, price and pieces in the shop
- Search by name, code or QR scan
- Filter by category, shipment or stock level
- Card, shipment and table views

## At the counter
- Scan a QR code or type a name to add an item
- Discounts in rupees or percent
- Hold a bill and come back to it
- Keyboard shortcuts for search and payment
- Returns

## Accounts
Cash, UPI and Card accounts with opening balance, money in and out, transfer, withdraw and day close.

## Stack
C#, .NET 8, EF Core, MySQL, React

## Architecture

```mermaid
flowchart LR
  ST[Branch staff] --> UI[React PWA]
  HO[Head office] --> UI
  UI --> API[.NET 8 API] --> DB[(MySQL)]
```

## Project structure (high level)

```text
Kashmira POS
|-- POS            scan or search, cart, discount, hold bill, pay
|-- Returns
|-- Stock          Products, My Stock
|-- Money          Accounts (cash, UPI, card, day close), Expenses
|-- Customers, Reports
|-- API            .NET 8 + EF Core
`-- Database       MySQL
```
