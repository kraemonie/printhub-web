# PrintCalc Web

The web version of [PrintCalc](https://github.com/kraemonie/print-calc-eclipse), a point-of-sale app for a print shop.
It has the same screens, prices and rules as the Java Swing app, and runs in any browser, on a computer or a phone.

**Live demo:** https://printcalc-theta.vercel.app

Demo accounts: `admin` / `admin123` and `cashier` / `cashier123`.

![Login](screenshots/login.png)

## Screens

| Cashier | Receipt |
|---|---|
| ![Cashier workspace](screenshots/cashier.png) | ![Sales receipt](screenshots/receipt.png) |

| Admin inventory | On a phone |
|---|---|
| ![Admin inventory and pricing](screenshots/admin.png) | <img src="screenshots/mobile-cashier.png" alt="Cashier workspace on a phone" width="260"> |

## What it does

- **Cashier:** choose a service and a paper size, set the page count, and add items to the order. Remove an item or clear the order. Enter the cash received to complete the payment and see the receipt with change. Today's sales are listed on the same screen.
- **Admin:** see paper stock with healthy, low and critical levels, restock or set an exact count, review today's sales, delete a sale, and download the daily CSV report.

Prices per page (Php):

| Service     | Short | A4 | Long |
|-------------|------:|---:|-----:|
| Print B&W   | 3     | 5  | 7    |
| Print Color | 5     | 7  | 10   |
| Xerox B&W   | 2     | 3  | 5    |
| Xerox Color | 5     | 6  | 8    |

## How it maps to the Java app

The whole app is one file, `index.html`. Its script is a port of the Java classes:

| Java (`print-calc-eclipse`)                 | Web (`index.html`)                                   |
|---------------------------------------------|------------------------------------------------------|
| `PrintCalc.PrintService` (abstract class)   | `class PrintService`, with a private `#name` field   |
| `BlackWhitePrinting`, `ColorPrinting`, `BlackWhiteXerox`, `ColorXerox` | the same four subclasses, each overriding `pricePerPage()` |
| `PrintCalc` (backend)                       | `class PrintCalc`: login, stock, orders, checkout, CSV |
| SQLite `printcalc.db`                       | the browser's `localStorage`                         |
| `PrintCalcUI` (Swing)                       | HTML and CSS, with the same colours and layout       |
| `saveDailyReport()` writes `sales_YYYY-MM-DD.csv` | **Save CSV Report** downloads the same file     |

The four OOP pillars are kept: encapsulation (private fields), abstraction (`PrintService`), inheritance (the four
services) and polymorphism (each service's own `pricePerPage()`).

## Data

Stock and sales are saved in the browser you use, so each device keeps its own data. Each paper size starts at 500 sheets.
Clearing the site's data in the browser resets stock and sales.

## Run it

Open `index.html` in a browser. It needs no build step and no server.

Pushes to `main` deploy to Vercel automatically.
