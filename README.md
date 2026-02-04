# VALO Invoice Generator

A sleek, dark-themed invoice creation and tracking web application for VALO.

![VALO Branding](https://img.shields.io/badge/VALO-Purple-8B5CF6?style=flat-square)

## Features

- ✅ **Create Invoices** — Client details, line items, quantities, rates
- ✅ **Auto-Calculations** — Subtotal, tax (10%), and total computed automatically
- ✅ **Auto-Increment Invoice Numbers** — Sequential numbering (INV-1001, INV-1002, etc.)
- ✅ **VALO Branding** — Purple (#8B5CF6) dark theme
- ✅ **PDF Export** — Print-ready invoice generation
- ✅ **Local Storage** — Invoice history persists between sessions
- ✅ **Status Tracking** — Mark invoices as Paid, Pending, or Unpaid

## Usage

Simply open `index.html` in any modern web browser. No server required!

```bash
open index.html
```

## Tech Stack

- Single-file HTML/CSS/JS
- No dependencies
- LocalStorage for data persistence
- CSS custom properties for theming

## Screenshots

The app features a split-pane layout with:
- **Left Sidebar**: Invoice history list with quick access
- **Main Area**: Invoice editor with real-time calculations

## Data Storage

All invoices are stored in your browser's LocalStorage:
- `valo_invoices` — Invoice data
- `valo_next_invoice_number` — Auto-increment counter

## License

MIT — Built for VALO
