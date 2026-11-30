# HIGHWAY29 Billing

An offline-first restaurant billing app for Windows and macOS. The billing computer stores menu data, tables, reports, and bills locally in SQLite, and hosts a private Waiter screen on the restaurant Wi-Fi for tablets.

## Features

- Casual mode with menu search, category filters, photo dish cards, prominent add buttons, quantity controls, order totals, and a 5% GST estimate.
- Waiter orders for multiple tables, saved to a shared open-order list. Waiters can reopen and edit orders, then send them to the desktop Biller queue. Each send starts a fresh order for the next table.
- The desktop Biller screen groups orders by waiter. Select a waiter to review prices, add or edit dishes, cancel an individual table order, and mark food ready. The phone list includes Edit order, Delete order, and Print order actions. Print requests from the phone are routed through the desktop billing computer to its selected printer. The current HIGHWAY29 logo is used on every receipt.
- The desktop Biller screen refreshes its waiter list every 30 seconds. The tablet Waiter route shows only the waiter interface, uses mobile and tablet layouts, displays each dish quantity on its menu button, and disables double-tap zoom.
- The waiter QR and tablet link appear in the desktop app’s Waiter screen. The mobile/tablet Waiter page hides the QR and link.
- Dine-in and delivery orders, with the dine-in table selector synchronized with Admin mode.
- Admin receipt designer with a live sample preview. Drag sections to reorder them, use touch-friendly up/down controls, add or remove standard sections, add custom text, adjust logo width and alignment, and edit address, phone, and footer. Saved layout is stored locally and applied to printed receipts.
- Direct thermal receipt printing to the printer selected in Admin mode without an in-app or Windows print preview. Receipt content is set inside the printer-safe width of the 80 mm roll, aligned to keep every amount printable, with a flush top and 1 mm bottom padding, centered HIGHWAY29 logo/address/phone, split CGST and SGST, and Tamil thank-you footer. The Admin screen lists installed Windows printers and remembers your selection on this device. Receipt printing can show or hide the tax section using the Admin toggle (off by default). In the Windows printer preferences, select the 80 mm receipt roll, zero margins, and enable the cutter if the driver exposes that setting.
- The desktop app opens full screen; press F11 to switch to windowed mode, smooth scrolling, and a theme-aware green scrollbar.
- Admin mode for creating, renaming, and removing categories, dishes, and tables. Menu import/export uses a portable ZIP with menu.json and dish photos in image_source; importing replaces menu categories and dishes while keeping tables and sales history. Dish records include name, price, optional description, and an uploaded photo.
- Sales reports with a date range or all-time view, completed order count, GST collected, best-selling dishes, and recent orders.
- Export date filtered order lists and GST summaries to Excel, or save the report as CSV. Resetting sales history deletes completed bills and archived waiter orders while keeping unbilled waiter orders.
- Light and dark themes.
- HIGHWAY29 branding uses the supplied logo in the app, the Windows executable icon, and mobile home-screen icons; the printed receipt logo stays separate.
- Orders entered on a tablet during a temporary connection loss are kept in that browser and sync when the billing computer is reachable again. Bills can be finalized after reconnecting.
- Local storage keeps the billing computer working during an internet outage. Waiter tablets still need the restaurant Wi-Fi connection to reach the billing computer.

## Run from source

Python 3.10 or newer is required. The desktop window uses pywebview and the WebView2 runtime on Windows. The restaurant computer hosts the app on its local network at port `8765`.

```bash
python -m pip install -r requirements.txt
python restaurant_billing/app.py
```

## Build the Windows executable

On Windows, install Python 3.12 and the Microsoft Edge WebView2 Runtime, then run:

```powershell
python -m pip install -r requirements.txt
pyinstaller --noconfirm --clean --onefile --windowed --name HIGHWAY29Billing --collect-all webview --collect-all flask --collect-all waitress --collect-all qrcode --collect-all PIL --collect-all openpyxl --add-data "restaurant_billing/ui;restaurant_billing/ui" restaurant_billing/app.py
```

The standalone app is created under `dist/HIGHWAY29Billing.exe`. Start it on the restaurant computer, keep the devices on the same Wi-Fi network, then open the Tablet link shown in the app on each waiter tablet. If Windows Firewall asks, allow access on private networks. The app remains usable on the billing computer when the internet is unavailable; waiter tablets still need a working local Wi-Fi connection to reach it.

## Install on macOS

Download `HIGHWAY29Billing-macOS-arm64.zip` for Apple Silicon or `HIGHWAY29Billing-macOS-x86_64.zip` for an Intel Mac. Extract the ZIP and move `HIGHWAY29Billing.app` to Applications. The app is ad hoc signed and has no Apple notarization, so macOS may block its first launch.

Direct thermal receipt printing and printer selection require the Windows app. On macOS, billing, waiter orders, menu management, and report exports use the same local SQLite data model.

## Data location

- Windows: `%APPDATA%\TableAndThymeBilling\`
- macOS/Linux: `~/.local/share/TableAndThymeBilling/` (or `$XDG_DATA_HOME` when set)

The folder contains `restaurant.sqlite3` and uploaded dish photos. Back up this folder to preserve the restaurant's records.

## Release

Push a version tag such as `v1.27.0`. The desktop release workflow builds the Windows executable and both macOS ZIPs, then publishes all three files in the same GitHub release. You can also run the workflow manually on a branch to build downloadable Actions artifacts.
