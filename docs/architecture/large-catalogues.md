---
title: Large catalogues
sidebar_position: 7
---

# Large catalogues

**In short.** We measured a demo shop holding 1,000, 10,000 and 100,000 products, and 10,000
products with 200,000 orders. No page sends more queries to the database as the catalogue or the
order history grows: the storefront, the front API and the back office ask the same number of
questions at every size. Time is another matter. The storefront stays under a second up to 10,000
products, and its category page and its search take several seconds at 100,000. In the back
office, the dashboard and the lists of orders and customers get slower with every order: 3 to 7
seconds with 100,000 orders, 8 to 14.5 seconds with 200,000. The figures below say which pages
hold, which need a setting or a component more, and which need a change in Thelia.

These are lab figures, measured on shared machines. The number of queries does not depend on the
machine and can be compared from one version to the next. The times are an order of magnitude:
the 100,000-product shop was installed twice, on two machines, with the same data and the same
number of queries, and its times differ by up to a factor of two.

## The shops measured

Each size is a fresh install with the demo data, to which a volume dataset is added by the test
command `thelia:test:volume:generate`.

| Size | Products | Combinations | Customers | Orders | Order lines | URLs |
|---|---:|---:|---:|---:|---:|---:|
| 1k | 1,000 | 2,205 | 500 | 1,000 | 2,460 | 4,620 |
| 10k | 10,000 | 22,033 | 5,000 | 10,000 | 25,012 | 40,620 |
| 100k | 100,000 | 220,710 | 50,000 | 100,000 | 249,883 | 400,620 |
| 10k, many orders | 10,000 | 22,033 | 50,000 | 200,000 | 500,703 | 40,620 |

Every product has a title and a URL in four languages, a price in two currencies, one to three
images, a material and often an origin and a warranty. Three products in five come in two to four
sizes. Products are spread over the 125 categories at the bottom of a tree of 155, unevenly, as in
a real catalogue: the largest category holds about 9,000 products at 100k, and one product in
five is also in a second category. Orders are spread over a year, with one to four lines; a few
customers place many orders.

Images reuse eight source files. A real shop has as many image files as products, and its image
cache is colder than the one measured here.

## Queries and time per page

Each cell gives the number of database queries of the page, then the time to its first byte.
The number of queries is the same in two campaigns on the same shop, and the same on another
machine. Times are medians of three calls after a warm-up call.

| Page | 1k | 10k | 100k | 10k, many orders |
|---|---|---|---|---|
| Home | 83 · 0.12 s | 83 · 0.12 s | 83 · 0.15 s | 83 · 0.31 s |
| Category (the largest) | 128 · 0.35 s | 128 · 0.52 s | 128 · 4.41 s | 128 · 0.85 s |
| Product | 156 · 0.30 s | 163 · 0.32 s | 152 · 0.39 s | 163 · 0.56 s |
| Search | 87 · 0.25 s | 87 · 0.31 s | 87 · 2.52 s | 87 · 0.59 s |
| Sitemap of the products | 8 · 0.02 s | 8 · 0.03 s | 8 · 0.06 s | 8 · 0.03 s |
| Account › orders | 323 · 0.43 s | 360 · 0.39 s | 330 · 0.57 s | 312 · 0.70 s |
| Front API, products | 31 · 0.11 s | 31 · 0.19 s | 31 · 1.93 s | 31 · 0.27 s |
| Back office, dashboard | 104 · 0.13 s | 104 · 0.54 s | 104 · 6.19 s | 104 · 14.54 s |
| Back office, products | 215 · 0.17 s | 215 · 0.20 s | 215 · 1.27 s | 215 · 0.30 s |
| Back office, products, last page | 115 · 0.13 s | 115 · 0.17 s | 115 · 1.25 s | 115 · 0.25 s |
| Back office, product sheet | 122 · 0.32 s | 126 · 0.30 s | 122 · 0.67 s | 126 · 0.40 s |
| Back office, product sheet saved | 26 · 0.05 s | 22 · 0.05 s | 26 · 0.06 s | 22 · 0.05 s |
| Back office, orders | 43 · 0.15 s | 42 · 0.42 s | 42 · 5.73 s | 42 · 9.68 s |
| Back office, orders, last page | 41 · 0.14 s | 41 · 0.42 s | 41 · 6.80 s | 40 · 10.08 s |
| Back office, order sheet | 81 · 0.14 s | 75 · 0.12 s | 78 · 0.20 s | 78 · 0.19 s |
| Back office, customers | 48 · 0.16 s | 48 · 0.38 s | 48 · 5.10 s | 48 · 8.89 s |
| Back office, customers, last page | 48 · 0.15 s | 48 · 0.39 s | 48 · 4.68 s | 48 · 9.66 s |
| Back office, customer sheet | 48 · 0.14 s | 49 · 0.13 s | 50 · 0.23 s | 50 · 0.29 s |

The product page, the account orders page and the order sheet do not show the same product, the
same customer or the same order at every size: their number of queries follows what the page
shows (combinations, lines of the order), not the size of the shop.

## Long jobs

| Job | 1k | 10k | 100k | 10k, many orders |
|---|---:|---:|---:|---:|
| Export of the product prices (CSV) | 0.6 s | 5.0 s | 71.3 s | 6.2 s |
| Export of the orders (CSV) | 0.3 s | 0.8 s | 10.6 s | 18.4 s |
| Export of the customers (CSV) | 0.2 s | 0.3 s | 2.0 s | 1.7 s |
| Import of the product prices (CSV) | 2.1 s | 15.8 s | 357.8 s | 24.9 s |
| Generation of the dataset | 0.8 s | 7.9 s | 104.2 s | 60.2 s |

Exports and the import are run from the console. The import reads a file of every price of the
dataset, in both currencies, as the shop holds them: it checks each row and has nothing to save.
An import that changes every price also writes them, and takes longer. The generation writes its
rows by multi-row inserts, without the events of the models: it is not the time an import of the
same catalogue would take.

## What holds, and what does not

**Holds at every size measured.** The home page, the product page, the order and customer
sheets, the save of a product sheet, the sitemap, and the first and last pages of the product
list of the back office. Their number of queries does not grow and their time stays under a
second, except the two pages of the product list of the back office, at about a second with
100,000 products.

**Needs a setting or a component more.**

- Search. The search of the shop reads the catalogue tables directly: 0.3 s at 10,000
  products, 1.5 to 2.5 s at 100,000. Above some tens of thousands of products, plan an external
  search engine.
- The front API. It takes 1.1 to 1.9 s at 100,000 products, with the same number of queries as
  at 1,000. A shared cache in front of the shop
  ([reverse proxy cache](../getting-started/reverse-proxy-cache.md)) serves the public answers it
  can keep without asking Thelia.
- The export and the import of the product prices. Both grow with the catalogue. The export takes
  about 0.5 to 0.7 ms per product, 50 to 70 seconds for 100,000 products; the import about 0.4 to
  0.8 ms per price, 3 to 6 minutes for the 441,420 prices of 100,000 products. Run them from the
  console or as a background job, not in a web request with a short time limit.
- The account orders page sends more than 300 queries, whatever the size of the shop. It holds,
  but it is the page of the storefront that asks the most.

**Does not hold, and needs a change in Thelia.**

- The category page. At 100,000 products its largest category, about 9,000 products, takes 3
  to 4.5 seconds, with the same number of queries as at 1,000. Its slowest queries (the URLs and
  the count of the products of the category) take under a second each; the rest is being
  analysed.
- The dashboard of the back office. On every display it computes the sales of six periods, from
  today to the previous year, twice each (with and without shipping), by adding up the order
  lines: 4 to 6 s with 100,000 orders, 10 to 14.5 s with 200,000.
- The lists of orders and customers of the back office. On every display they compute the bounds
  of their amount filters over the whole order history: 3 to 7 s with 100,000 orders, 8 to 10 s
  with 200,000. The first page and the last page cost the same.

## How the figures are measured

| | |
|---|---|
| Date | 2026-11-30 |
| Version | Thelia 3.5.0 in development (main branch of the core), Flexy from its development branch |
| Shop | Fresh install with the demo data, then the volume dataset (seed 306, base date 2026-11-01) |
| Mode | `APP_ENV=prod`, assets compiled, shared cache of API resources left as installed (off) |
| Server | Apache and PHP-FPM, PHP 8.3, over HTTP/2 with TLS |
| Database | MySQL 8.0.46, as installed on the runner, no tuning |
| Machine | GitHub-hosted runner, 4 vCPU (Intel Xeon 6975P-C, AMD EPYC 7763, 9V45 or 9V74), 15 GB; one machine per size |
| Measure | `thelia:test:volume:measure`, three calls per page after a warm-up call, two campaigns compared |

The number of queries of a page is read from the database server itself (its `Questions`
counter) before and after each call, so it counts everything the page asks, including what runs
after the response is sent. It is exact only while nothing else talks to the database server.
The pages and jobs measured, and their order, are in `setup/volume/pages.yaml` of the core.

The two installs of the 100,000-product shop give the same fingerprint of the generated rows:
the dataset does not depend on the machine nor on the order in which an install numbers its
modules.

After the measure, a browser walks each shop as a person would: a category, a product put into
the cart, the cart, then the dashboard, lists and sheets of the back office. Every screen
rendered at every size, without error in the browser console.

## Measure it yourself

The protocol, with its commands, is in
[`setup/volume/README.md`](https://github.com/thelia/thelia/blob/main/setup/volume/README.md)
of the core. In short, on a disposable shop:

```bash
php bin/install --with-demo --with-admin
APP_ENV=dev php bin/console thelia:test:volume:generate --products=10000 --orders=10000 --customers=5000 --force
# serve the shop with APP_ENV=prod, then:
php bin/console thelia:test:volume:measure --base-url=https://my-shop.test --runs=3 --output=var/volume-1.json
php bin/console thelia:test:volume:measure --base-url=https://my-shop.test --runs=3 --skip-jobs --compare=var/volume-1.json
APP_ENV=dev php bin/console thelia:test:volume:purge
```

:::danger Never on a live shop
These commands write hundreds of thousands of rows. They refuse the production environment and a
database holding orders they did not write, unless `--force`. Run them on a copy you can throw
away.
:::
