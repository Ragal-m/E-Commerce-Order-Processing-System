![Scent & Grain — E-Commerce Order Processing System](Scent-and-Grain/docs/cover.svg)

<p align="center">
  <a href="Scent-and-Grain/Case-Study.pdf"><strong>Read the case study</strong></a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="Scent-and-Grain/Scent-and-Grain-ERD.png">Database diagram</a> ·
  <a href="#run-locally">Run locally</a>
</p>

## Overview

Scent & Grain is a perfume and leather goods store built with **Python, Flask and MySQL**. Customers can follow an order from checkout to delivery. Staff use the same inventory records to fulfill orders, replenish stock and track sales.

The central design question was how to keep the cart, payment and stock consistent when a checkout fails or two customers try to buy the last item.

| Products | Database tables | Staff reports | Account types |
| :---: | :---: | :---: | :---: |
| 18 | 13 | 5 | 3 |

## Screenshots

[![Storefront with perfume prices and stock availability](Scent-and-Grain/docs/storefront.png)](Scent-and-Grain/docs/storefront.png)

| Customer checkout | Sales dashboard |
| :--- | :--- |
| [![Shipping, promo code and order total](Scent-and-Grain/docs/checkout.png)](Scent-and-Grain/docs/checkout.png) | [![Sales, best sellers and order status](Scent-and-Grain/docs/dashboard.png)](Scent-and-Grain/docs/dashboard.png) |

[Explore the full 16-page case study](Scent-and-Grain/Case-Study.pdf)

## Features by role

| Role | What you can do |
| --- | --- |
| Customer | Search by name, browse by category and audience, manage a cart, apply a promo code and track orders. |
| Store manager | Edit products, filter inventory by stock level, receive deliveries, update shipping status and review sales. |
| Admin | Perform manager tasks and manage staff accounts, categories and suppliers. |

The [reporting module](Scent-and-Grain/website/reports.py) covers daily sales, top customers, best sellers, outstanding supplier orders and promo usage.

## Technology stack

| Layer | Implementation |
| --- | --- |
| Storefront | Jinja templates, HTML, CSS and JavaScript |
| Application | Python, Flask, PyMySQL and bcrypt |
| Database | MySQL 8, foreign keys, check constraints, stored procedures and triggers |

## Database design

[Detailed schema with keys](Scent-and-Grain/Scent-and-Grain-ERD.png) · [Crow’s-foot relationships](Scent-and-Grain/Scent-and-Grain-Relationships.png) · [SQL definitions](Scent-and-Grain/database_DDL.sql)

**Why keep a price on each order line?** The catalog price can change tomorrow. Each line stores the quantity and unit price paid, so past orders still show the original amount. The composite key on order and product keeps one line per product.

### Checkout

A declined test card leaves the cart ready for a retry. After approval, the [checkout procedure](Scent-and-Grain/database_DDL.sql#L224) locks the relevant rows and rechecks the order before it commits.

```mermaid
flowchart TD
    A[Review cart and shipping] --> B{Test card approved?}
    B -->|No| C[Keep cart for retry]
    B -->|Yes| D[Lock rows and check stock, promo and total]
    D --> E{Checks pass?}
    E -->|No| F[Roll back changes]
    E -->|Yes| G[Save order, lines and payment]
    G --> H[Reduce stock, clear cart and commit]
```

### Supplier deliveries

One shipment can contain several products. The [receipt procedure](Scent-and-Grain/database_DDL.sql#L207) and [stock trigger](Scent-and-Grain/database_DDL.sql#L198) apply the quantities when a pending delivery becomes received. A second confirmation cannot add the same stock again.

## Project structure

```text
├── README.md
└── Scent-and-Grain/
    ├── website/             Flask app, reports, templates and assets
    ├── database_DDL.sql     Tables, triggers and procedures
    ├── database_DML.sql     Sample catalog, accounts and orders
    ├── .vscode/             Run and debug settings
    ├── docs/                Screenshots and cover
    ├── Scent-and-Grain-ERD.png
    ├── Scent-and-Grain-Relationships.png
    └── Case-Study.pdf       16-page project walkthrough
```

## Run locally

Use Python 3.11+ and MySQL 8.0.16+.

**1. Get the project**

```sh
git clone https://github.com/Ragal-m/E-Commerce-Order-Processing-System.git
cd E-Commerce-Order-Processing-System/Scent-and-Grain
```

If you downloaded the ZIP, extract it and open the inner `Scent-and-Grain` folder in VS Code. Run the remaining commands from that folder.

**2. Initialize MySQL once**

In MySQL Workbench, run [database_DDL.sql](Scent-and-Grain/database_DDL.sql) and then [database_DML.sql](Scent-and-Grain/database_DML.sql). These scripts create and populate a separate database called `scent_and_grain_portfolio`. If that name already exists, use a fresh MySQL instance to avoid changing existing data.

**3. Install dependencies and start Flask**

Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r website\requirements.txt
.\.venv\Scripts\python.exe website\app.py
```

<details>
<summary>macOS and Linux</summary>

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r website/requirements.txt
.venv/bin/python website/app.py
```

</details>

The default MySQL address is `127.0.0.1:3306`. Set `UC_DB_USER` to change the database username and enter your MySQL password at the prompt if required. Open [the local store](http://127.0.0.1:8080/).

## Try it yourself

> These sample accounts are public. Use them only in an isolated local environment. Keep the development server private and use fictional card and shipping details.

| Role | Local account | Local password |
| --- | --- | --- |
| Customer | omar@example.com | ScentGrain27! |
| Store Manager | manager@example.com | GrainManager27! |
| Admin | admin@example.com | ScentGrain27! |

On a fresh installation, the 12 sample payments total **EGP 80,857.02**. Try these checks in order.

| Action | Expected result |
| --- | --- |
| Sign in as the customer and apply `TEN` to the starting cart. | The total falls by EGP 700. |
| Enter shipping details, choose Card and select the test card ending in `9995`. | The payment is declined and the cart stays intact. |
| Retry with the test card ending in `4444`. | The order appears in order history and stock decreases. No money is charged. |
| Sign in as manager and open Orders. | The new order can advance from Processing to Shipped to Delivered. |
| Confirm supplier order #302 in Deliveries. | Stronger With You Powerfully gains 10 units exactly once. |

Local checkout runs without provider credentials. The optional Paymob integration requires separate configuration and live verification before production use.

## Project context

Portfolio presentation by **[Mahmoud Elragal](https://github.com/Ragal-m)**. Scent & Grain was built as a team project. Product names and photos belong to their respective owners. This educational storefront is independent of the brands shown.
