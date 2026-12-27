# Arabic Store Management

A family store takes orders online and by message. The Arabic mobile view brings stock, negotiated prices and completed sales together. Screenshots use synthetic examples.

![Synthetic dashboard](assets/screenshots/dashboard.png)

## View the demo

Open the [guided demo](docs/DEMO.md). This portfolio repository contains screenshots and engineering notes. The private application and store database are excluded.

## Verification scope

Verified the published evidence against its SHA-256 manifest. [Historical tests](TESTS.md) describe a separate environment. Current deployment status was not checked.

**Deployed family business system** · [Product tour](docs/DEMO.md) · [Architecture](ARCHITECTURE.md) · [Verification](TESTS.md)

## What the owner sees

Three desk organizers at 9 JOD each normally cost the buyer 27 JOD. The owner accepts 26 JOD for the goods and adds 2 JOD for delivery. The customer pays **28 JOD**. With a unit cost of 4 JOD, the store records **26 JOD in sales and 14 JOD in gross profit**.

![Arabic ledger showing 26 JOD in sales, 12 in cost and 14 in gross profit](assets/screenshots/finance.png)

The example uses synthetic data. The app keeps delivery separate and leaves unknown inventory values blank until the owner enters quantities and costs.

## How it works

- **Inventory** tracks color, size and shape per variant, with separate cost, selling price and stock. A catalog refresh preserves local counts and prices.
- **Orders** support direct sales, discounts, revised prices and delivery charges. The owner can amend or cancel an order and review stock movements.
- **Monitoring** checks website orders every five minutes with Playwright. A separate process filters repeated events before Web Push alerts reach the iPhone PWA.
- **Deployment** runs a Python WSGI app and SQLite on Oracle Cloud ARM64. Caddy handles HTTPS, Gunicorn serves requests, and systemd supervises the app and scheduled work.

## Deployment status on 14 December 2026

| Area | Evidence and boundary |
| --- | --- |
| Web app | HTTPS responded after a server reboot. The app and its original timers recovered. |
| Catalog | Automatic refresh is in place. Product identity mapping and physical counts remain incomplete. |
| Orders | The read-only monitor handled an empty list. **Automatic production import and stock reservation from website orders remain disabled.** |
| Alerts | A test push reached an iPhone. A real new order and the revised notification categories still need device verification. |
| Data | Integrity and foreign-key checks passed. Automated SQLite snapshots stay on the server. Off-server backup is pending. |

The recovered Catalog & Options candidate passed **96/96 tests** in isolation. It predates the final monitoring and notification changes. This case study documents the deployed system separately from those test results. It contains no production source, endpoints or business data.

[Review the test evidence](TESTS.md) · [Discuss a similar project](https://payhip.com/naeemautomation/contact)

[Usage and permissions](NOTICE.md)
