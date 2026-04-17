# FLIK Merchant Dashboard - User Guidelines

**Document Version:** 2.0  
**Last Updated:** April 17, 2026  
**Platform:** FLIK Merchant Dashboard (merchant.flik.co.id)  
**Language:** Indonesian (primary) & English

---

## Table of Contents

1. [Login](#login)
2. [Main Navigation](#main-navigation)
3. [Home Page](#home-page)
4. [Dashboard](#dashboard)
5. [Saldo (Balance)](#saldo-balance)
6. [FLIK Checkout](#flik-checkout)
   - [Personalisasi Checkout](#personalisasi-checkout)
   - [Invoice](#invoice)
   - [Order Form](#order-form)
   - [Toko Offline](#toko-offline)
7. [FLIK Shipping](#flik-shipping)
   - [Pengiriman](#pengiriman)
   - [Multiple Warehouse](#multiple-warehouse)
   - [Lacak Pengiriman](#lacak-pengiriman)
   - [Pengaturan Pengiriman](#pengaturan-pengiriman)
8. [Cek Red Zone](#cek-red-zone)
9. [Bulk Purchase](#bulk-purchase)
10. [Common UI Elements](#common-ui-elements)

---

## Login

**URL:** https://merchant.flik.co.id

### Steps
1. Navigate to the login page
2. Enter your email address in the email field
3. Enter your password in the password field
4. Click the "Masuk" (Login) button to authenticate

### Credentials
| Field | Value |
|-------|-------|
| Email | tech+shopify+sanity@flik.co.id |
| Password | FbWuzkhY43p5SnUX |
| Store Name | Flik Sanity Store |

---

## Main Navigation

### Top Bar Actions
| Button | Location | Purpose |
|--------|----------|---------|
| Beli Kredit | Right side | Purchase merchant credits |
| Produk Kami | Right side | View FLIK products |
| Menu Settings | Far right | Open settings menu (gear icon) |
| Flik Sanity Store | Far right | Profile dropdown |

### Sidebar Menu Structure
| Menu Item | Type | URL |
|-----------|------|-----|
| Home | Main menu | `/` |
| Dashboard | Main menu | `/dashboard/` |
| Saldo | Main menu | `/saldo/` |
| FLIK Checkout | Expandable | - |
| FLIK Shipping | Expandable | - |
| Cek Red Zone | Main menu | `/jagokurir/cek-red-zone/` |
| Bulk Purchase | Main menu | `/bulk-purchase/` |

### Submenu Items (after expanding FLIK Checkout)
- Personalisasi Checkout
- Invoice
- Order Form
- Toko Offline

### Submenu Items (after expanding FLIK Shipping)
- Pengiriman
- Multiple Warehouse
- Lacak Pengiriman
- Pengaturan Pengiriman

---

## Home Page

**URL:** `/`

### Buttons (6 total)
| Button | Class | Location | Purpose |
|--------|-------|----------|---------|
| (hamburger menu) | - | Left sidebar | Open/close sidebar |
| Beli Kredit | `flik-button flik-button-sm !bg-[#EBF5FF] text-[#1C64F2]` | Top bar | Purchase credits |
| Produk Kami | `flik-button flik-button-sm ...` | Top bar | View products |
| Menu Settings | - | Top bar right | Settings menu |
| Flik Sanity Store | - | Top bar right | Profile menu |
| Jumlah transaksi | Border button | Main content | View transaction count metric |
| Total GMV | Border button | Main content | View GMV metric |

### No Input Fields

### No Tables

---

## Dashboard

**URL:** `/dashboard/`

### Buttons (6 total)
| Button | Class | Location | Purpose |
|--------|-------|----------|---------|
| Beli Kredit | Primary blue | Top bar | Purchase credits |
| Produk Kami | Primary blue | Top bar | View products |
| Menu Settings | Icon button | Top bar | Settings |
| Flik Sanity Store | Profile button | Top bar | Profile menu |
| (chart controls) | Dropdown | Main content | Filter chart data |

### No Input Fields

### No Tables

---

## Saldo (Balance)

**URL:** `/saldo/`

### Overview
View merchant balance, transaction history, and manage funds.

### Buttons (10 total)
| Button | Class | Purpose |
|--------|-------|---------|
| Beli Kredit | `flik-button flex flex-row gap-2` | Purchase credits |
| Cairkan Dana | `flik-button-outline ...` | Withdraw funds to bank |
| Pengaturan Akun | `flik-button-light ...` | Open account settings |
| Tipe Transaksi | `flik-button-secondary ...` | Filter dropdown by transaction type |
| Export | `flik-button ...` | Export transaction data |

### Input Fields (2)
| Field | Type | Placeholder | Purpose |
|-------|------|-------------|---------|
| Search | Text | "Cari data order" | Search transactions |
| Date filter | Date picker | - | Filter by date range |

### No Tables

---

## FLIK Checkout

### Personalisasi Checkout

**URL:** `/flik-checkout/personalisasi-checkout/`

#### Overview
Customize the checkout page appearance, payment methods, and shipping options.

#### Sections (Accordion/Disclosure) - 4 total
| Section | ID | Purpose |
|---------|-----|---------|
| Appearance | `headlessui-disclosure-button-v-0-0` | Customize checkout look |
| Payment Method | `headlessui-disclosure-button-v-0-2` | Configure payments |
| Shipping Method | `headlessui-disclosure-button-v-0-4` | Set up shipping |
| CAPI Token Meta Ads | `headlessui-disclosure-button-v-0-6` | Meta Ads tracking |

#### Buttons (13 total)
| Button | Class | Purpose |
|--------|-------|---------|
| Appearance | `flex w-full justify-between ...` | Expand section |
| Payment Method | `flex w-full justify-between ...` | Expand section |
| Shipping Method | `flex w-full justify-between ...` | Expand section |
| CAPI Token Meta Ads | `flex w-full justify-between ...` | Expand section |
| Bayar | `flik-button px-12` | Save and proceed to payment |
| Sebelumnya | `flik-button-secondary ... cursor-not-allowed` | Previous step (disabled) |
| Sebelumnya | `flik-button-secondary ...` | Previous step (enabled) |
| Selanjutnya | `flik-button-secondary ...` | Next step |
| Submit | `flik-button ...` | Submit configuration |

#### No Input Fields

#### No Tables

---

### Invoice

**URL:** `/flik-checkout/invoice/`

#### Overview
Manage and share invoice links to customers.

#### Buttons (22 total)
| Button | Class | Purpose |
|--------|-------|---------|
| Salin link | `flik-button-light ... text-xs` | Copy invoice link (x10 instances) |
| Prev | Pagination button | Previous page |
| 1 | Pagination (current) | Page 1 (disabled) |
| 2, 3, 4, 5 | Pagination | Navigate to page |
| Next | Pagination button | Next page |

#### Table
| Headers | 6 columns |
|---------|-----------|
| ID Cart | Unique identifier |
| Order/Nama Cart | Order name |
| Shopper | Customer info |
| Tanggal Dibuat | Creation date |
| Total | Amount |
| Link Cart | Invoice link |

**Row count:** 10 per page

#### Input Fields (1)
| Field | Type | Placeholder |
|-------|------|-------------|
| Search | Text | "Cari data order" |

---

### Order Form

**URL:** `/flik-checkout/order-form/list/`

#### Overview
Create and manage order forms for product sales.

#### Buttons (24 total)
| Button | Class | Purpose |
|--------|-------|---------|
| Status | `flik-button-secondary ...` | Filter dropdown by status |
| Buat Order Form | `flik-button ...` | Create new order form |
| Action (x7) | `popover__button` | Per-row actions |

#### Table
| Headers | 7 columns |
|---------|-----------|
| Order Form | Form name |
| Visitors | Visitor count |
| Page Views | View count |
| Data Masuk | Submissions |
| Paid | Payment status |
| Status | Current status |
| Action | Actions |

**Row count:** 7 per page

#### Input Fields (1)
| Field | Type | Placeholder |
|-------|------|-------------|
| Search | Text | "Cari order form" |

---

### Toko Offline

**URL:** `/flik-checkout/toko-offline/`

#### Overview
Manage offline store staff and roles for in-person sales.

#### Buttons (15 total)
| Button | Class | Purpose |
|--------|-------|---------|
| Ajukan Segera hadir | `relative cursor-not-allowed ...` | Request feature (DISABLED) |
| Role | `flik-button-secondary ...` | Filter by role |
| Nama | Header | Sort by name |
| Email | Header | Sort by email |
| Status | Header | Sort by status |
| Role | Header | Sort by role |
| Tanggal Pembuatan | Header | Sort by date |
| Prev | Pagination | Previous page |
| 1 | Pagination | Current page |
| Next | Pagination | Next page |

#### Table
| Headers | 5 columns |
|---------|-----------|
| Nama | Staff name |
| Email | Email address |
| Status | Active/Inactive |
| Role | Kasir/Admin |
| Tanggal Pembuatan | Creation date |

**Row count:** 5 per page

#### Input Fields (7)
| Field | Type | Purpose |
|-------|------|---------|
| Search | Text | "Cari Nama Kasir atau Email" |
| Checkbox 1-6 | Checkbox | Select staff members |

---

## FLIK Shipping

### Pengiriman

**URL:** `/flik-shipping/pengirim/`

#### Overview
Manage all shipments and create new shipping orders.

#### Buttons (55 total)
| Button | Class | Purpose |
|--------|-------|---------|
| Semua | `flik-button-secondary ...` | Show all shipments |
| Beli Kredit | Primary | Top bar |
| Produk Kami | Primary | Top bar |
| Warehouse | `flik-button-secondary ...` | Filter by warehouse |
| Layanan | `flik-button-secondary ...` | Filter by service |
| Status | `flik-button-secondary ...` | Filter by status |
| Buat Pengiriman | `flik-button ...` | Create new shipment |
| Column headers | Header | Sort columns |
| Action (x10) | `popover__button` | Row actions |

#### Table
| Headers | 9 columns |
|---------|-----------|
| Nomor Batch | Batch number |
| Tanggal Dibuat | Creation date |
| Alamat Pickup | Pickup address |
| Layanan | Shipping service |
| Order COD | COD orders count |
| Order Non COD | Non-COD orders |
| Pembayaran | Payment status |
| Sumber | Order source |
| Status | Current status |
| Aksi | Actions |

**Row count:** 10 per page

#### Input Fields (2)
| Field | Type | Placeholder |
|-------|------|-------------|
| Search | Text | - |
| Filters | Dropdowns | Warehouse, Layanan, Status |

---

### Multiple Warehouse

**URL:** `/flik-shipping/multiple-warehouse/`

#### Overview
Manage multiple warehouse locations for shipping operations.

#### Available Warehouses (3)
1. **Jl. Sukaraja II No.15** - Sukaraja, Kec. Cicendo, Kota Bandung, Jawa Barat 40175
2. **Jl. Raya Cilandak KKO No.129 13** - Cilandak Tim., Ps. Minggu, Kota Jakarta Selatan
3. **GoWork Arkadia Green Park** - Tower G, 8th Floor, Jl. TB Simatupang No.Kav. 88

#### Buttons
| Button | Purpose |
|--------|---------|
| Warehouse dropdown | Select warehouse location |

---

### Lacak Pengiriman

**URL:** `/flik-shipping/lacak-pengiriman/`

#### Overview
Track shipment status and delivery progress.

#### Buttons (6 total)
| Button | Purpose |
|--------|---------|
| Search/Cek | Check tracking status |

#### Input Fields (1)
| Field | Type | Purpose |
|-------|------|---------|
| Tracking number | Text | Enter AWB/tracking number |

---

### Pengaturan Pengiriman

**URL:** `/flik-shipping/pengaturan-pengiriman/`

#### Overview
Configure available shipping couriers and services.

#### Courier Options (69 checkboxes total)

| Courier | Services |
|---------|----------|
| JNE | Express, Reguler, Truck |
| J&T | Express, Regular |
| SiCepat | ALL, SIUNT, PAKET, HALU |
| AnterAja | Regular, Same Day, Instant |
| Ninja Xpress | Standard, Priority |
| Sicepat | GOKIL, REG, SUPER, Halu |
| IDN | IDN Wallet |
| GRAB | Express, Instant |
| GOJEK | Same Day, Instant |
| POS | Indonesia, Kilat, Express |
| TIKI | SDS, Reguler, Halu |
| Wahyu | Express |
| Lion Parcel | Parcel, Cargo |
| Pahala | Kargopos, Cargo |
| JET | Express |
| STAR | Cargo |
| Cahaya | Express |
| Indo | Paket |
| Nusantara | Card |
| CPS | Express |
| DSE | Express |
| RPX | Same Day, Over Night |
| First | Cargo |
| KGX | Express |
| CDL | Express |
| RBX | Express |
| LEX | Express |
| AND | Express |
| ICC | Express |
| SWA | Express |

#### Input Fields (69)
| Field | Type | Purpose |
|-------|------|---------|
| Courier checkboxes | Checkbox | Enable/disable couriers |

---

## Cek Red Zone

**URL:** `/jagokurir/cek-red-zone/`

#### Overview
Check if an address is in a "red zone" - areas with delivery restrictions.

#### Buttons (6 total)
| Button | Purpose |
|--------|---------|
| Check button | Check address status |

#### Input Fields (2)
| Field | Type | Purpose |
|-------|------|---------|
| Address | Text | Enter address to check |
| Courier | Dropdown | Select courier to check |

---

## Bulk Purchase

**URL:** `/bulk-purchase/`

#### Overview
Purchase credits or products in bulk for your store.

#### Buttons (11 total)
| Button | Purpose |
|--------|---------|
| Action buttons | Purchase products |

#### Table
| Content | Product details |
|---------|-----------------|
| Product info | Name and description |
| Price | Unit price |
| Quantity | Available stock |
| Actions | Purchase buttons |

---

## Common UI Elements

### Button Styles

| Class | Style | Use Case |
|-------|-------|----------|
| `flik-button` | Primary blue | Main actions |
| `flik-button-secondary` | Secondary outline | Secondary actions |
| `flik-button-light` | Light background | Tertiary actions |
| `flik-button-outline` | Border only | Tertiary actions |
| `cursor-not-allowed` | Grayed out | Disabled buttons |

### Input Field Placeholders

| Page | Placeholder |
|------|-------------|
| Saldo | "Cari data order" |
| Invoice | "Cari data order" |
| Order Form | "Cari order form" |
| Toko Offline | "Cari Nama Kasir atau Email" |

### Pagination Pattern
- Prev / Next buttons
- Page numbers (1, 2, 3, 4, 5...)
- Current page disabled
- First/last page navigation

---

## Support

For additional help:
- Contact FLIK support team
- Check FLIK documentation website
- Reach out via merchant support chat

---

*Document generated: April 17, 2026*  
*FLIK Merchant Dashboard User Guidelines v2.0*
