# Architecture

[Overview](README.md) · [Product tour](docs/DEMO.md) · [Evidence](TESTS.md)

## Owner transactions

```mermaid
flowchart TD
    Owner["Arabic browser or iPhone PWA"] -->|HTTPS| Proxy["Caddy"]
    Proxy --> App["Gunicorn and Python WSGI"]
    App -->|Manual orders and sales| Store[("SQLite")]
    Catalog["Scheduled catalog refresh"] -->|Source metadata| Store
    Store --> Backup["Validated local snapshots"]
```

The Oracle Cloud ARM64 host runs the application under systemd. The browser sends owner actions through an authenticated session. The app validates the request and writes the order, its lines and stock movements together. Price and cost snapshots preserve the sale when a product changes later.

**Stock rules.** Each option has its own SKU. Available units equal counted units less active reservations. An unknown count stays unknown. A manual reservation reduces availability, a cancellation releases it and a sale reduces physical stock. These rules do not authorize a website scan to reserve stock.

**Catalog boundary.** A scheduled read collects product metadata. New discoveries need owner confirmation before an external ID can identify a saleable variant. A shared ID or missing option can make an order ambiguous. An absent item in a scan does not justify deleting inventory. Source price changes remain visible for review.

## Website alerts

```mermaid
flowchart TD
    Site["Website orders"] -->|Read only| Watch["Playwright scan every five minutes"]
    Watch -->|New observations| Bridge["Notice bridge"]
    Watch -->|Temporary failure| Recovery["Bounded recovery"]
    Bridge -->|Deduplicate| Queue[("Local notices")]
    Queue --> Push["Web Push worker"]
    Push --> Phone["iPhone PWA"]
```

The bridge checks for new observations every minute. Duplicate suppression prevents a repeatedly visible order from generating a fresh alert on every scan. A failed scan has a limited recovery path. It cannot establish that an order was cancelled or that stock should change.

A successful push service response and a message displayed on the phone are different observations. A delivery attempt can have an uncertain outcome. The system makes no exactly-once delivery guarantee.

## Recovery and evidence

The reviewed backup implementation takes SQLite online snapshots, checks integrity and foreign keys, and restores into a new file. Its timer specifies a six-hour schedule. Local backups share the server's failure risk. Automated off-server copies still need configuration and a restore drill.

The monitoring diagram reflects deployment records. The private candidate contains earlier sync and push code. It cannot reproduce the complete deployed alert path.
