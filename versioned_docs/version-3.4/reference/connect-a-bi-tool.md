---
title: Connect a BI tool
sidebar_position: 6
---

# Connect a business intelligence tool

A business intelligence (BI) tool such as Metabase, Superset or Looker Studio can chart the figures of a shop, such as revenue by month, best sellers and best customers, without any code on the Thelia side. This page shows how to give the tool a safe access to the data, the reference queries that give the same figures as the back office, the traps of the data model, and the API as the alternative to a database access.

The reference figures below come from the demo shop (`--with-demo`), on a copy of its database. The dates of the demo orders are relative to the day the demo was imported, so the monthly figures depend on that day; the totals do not.

## Choose how to read the data

| | Database access (read-only account) | API |
|---|---|---|
| Fits | A BI tool that speaks SQL, a shop with a lot of orders | A tool that reads JSON, a hosted shop with no database access |
| Figures | Your own queries, as many as you want | What the resources return, page by page |
| Taxes, discounts and rounding | You compute them: see [the traps](#the-traps-of-the-data-model) | Already applied by the resources |
| Access control | The grants you give the account | The permissions of the administrator, see [Authentication](../api/authentication.md) |

The rest of the page covers the database access first, then [the API](#through-the-api).

## Prepare the access

Never connect a BI tool with the account of the shop: it can write, and it sees every table. Create an account that can read the tables the queries need, and nothing else. On a production shop, point the tool at a replica or a copy of the database rather than at the live one, so that a heavy query does not slow the shop down.

```sql
CREATE USER 'bi_reader'@'%' IDENTIFIED BY '<a long random password>';

GRANT SELECT ON shop.`order`            TO 'bi_reader'@'%';
GRANT SELECT ON shop.order_product      TO 'bi_reader'@'%';
GRANT SELECT ON shop.order_product_tax  TO 'bi_reader'@'%';
GRANT SELECT ON shop.order_status       TO 'bi_reader'@'%';
GRANT SELECT ON shop.product            TO 'bi_reader'@'%';
GRANT SELECT ON shop.product_category   TO 'bi_reader'@'%';
GRANT SELECT ON shop.category_i18n      TO 'bi_reader'@'%';
```

Run these statements as a MariaDB user that can create accounts: `root`, or the database administrator of your hosting (on DDEV, `ddev mysql -u root -proot`). Replace `shop` with the name of the database, the `DATABASE_NAME` of the shop's `.env.local` (`db` on DDEV), and `'%'` with the host the BI tool connects from. Then check that the account is read-only:

```shell
mysql -u bi_reader -p shop -e "UPDATE \`order\` SET postage = 0 WHERE id = 0"
# ERROR 1142 (42000): UPDATE command denied to user 'bi_reader'@'…' for table 'order'
```

The same attempt with `INSERT` and `DELETE` is refused with the same error, a `SELECT` on `customer` is refused, and so is any other database.

Run this check from the machine the BI tool connects from. On the database server itself, an anonymous account (`''@'localhost'`, present on some installs) takes precedence over `'bi_reader'@'%'` and the login fails with `ERROR 1045 (28000): Access denied`, which looks like a wrong password but is not.

### Tables to read, and tables to leave alone

:::note What stays stable
These are the seven tables the queries below read. Within a version line (3.4.0, 3.4.1…), these tables and the columns the queries use do not change. A minor version (3.4 to 3.5) may change them: its upgrade notes say so, and this page is updated with it. `config` is read once, to check the rounding mode, and is deliberately left out: see [Reference queries](#reference-queries).
:::

| Safe to grant | Why |
|---|---|
| `order`, `order_product`, `order_product_tax`, `order_status` | What was sold, when, at which price and tax |
| `product`, `product_category`, `category_i18n` | What the lines refer to. Add `product_i18n` if the BI tool must show product titles. |

| Leave alone | Why |
|---|---|
| `customer`, `address`, `order_address`, `admin_log` | Personal data: names, addresses, e-mail, what administrators did. The queries below group by `customer_id` and never need the rest. |
| `cart`, `cart_item`, the cache and session tables | Technical and large; a BI tool scanning them loads the shop for nothing |

If a report needs the name of a customer, grant the single columns it needs (`GRANT SELECT (id, firstname, lastname) ON shop.customer …`) after checking what your privacy rules allow.

## Reference queries

All the queries count the **orders that earned revenue**: those whose status is `paid`, `processing` or `sent`, as the [sales report](../back-office/sales-report.md) does with its paid-orders switch. They compute the amount of an order the way the core does (`Order::getTotalAmount()`): the lines with their taxes, rounded to the cent as a sum, minus the discount (never more than the lines, and a missing discount counts as zero), plus the shipping costs.

The lines are rounded by the **rounding mode** of the shop, and the queries below are written for the default one, **sum of roundings** (the unit price and the unit tax are rounded to the cent, then multiplied by the quantity). Read the mode before you trust a figure, once, with the account of the shop (`DATABASE_USER` and `DATABASE_PASSWORD` in its `.env.local`; `ddev mysql` on DDEV) or an administrator, and not with `bi_reader`: the `config` table also holds secrets such as `form.secret`, so the read-only account is not granted it.

```sql
SELECT name, value FROM config
WHERE name IN ('order_rounding_mode', 'last_sum_of_roundings_order_id');
```

No `order_rounding_mode` row, or `1`, is the default mode. `2` is **rounding of sums**, used by shops that sell by weight or volume: the line is multiplied at full precision and its total is rounded. In that mode, replace the line expression of the queries below, the `ROUND(op.quantity, 3) * (…)` product inside `SUM(…)`, by:

```sql
ROUND(CAST(ROUND(op.quantity, 3) * (
  IF(op.was_in_promo = 1, op.promo_price, op.price) + (
    SELECT COALESCE(SUM(IF(op.was_in_promo = 1, opt.promo_amount, opt.amount)), 0)
    FROM order_product_tax opt WHERE opt.order_product_id = op.id)) AS DECIMAL(20,6)), 2)
```

The difference is not a few cents on a shop selling by weight: 1 250 g at 0,0148 per gram is 18,50 in rounding of sums and 12,50 in the default mode. The order total is rounded to the cent in both modes.

A shop that switched with `thelia:order:rounding-mode` keeps the old rule for the orders it had already placed: those whose id is up to `last_sum_of_roundings_order_id` (no such row means none). Use the default expression for them (`AND o.id <= <that id>`), the replacement for the others (`AND o.id > <that id>`), and add the two results. On a copy of the demo shop with a weight line on an order placed before the switch, the replacement alone gave 257,40 where the core gives 247,70.

Expected results on the demo shop: **53 orders** and **113 976,00** of revenue, an average basket of **2 150,49**.

### Revenue by month

```sql
SELECT DATE_FORMAT(sub.created_at, '%Y-%m') AS month,
       COUNT(*)                             AS orders,
       SUM(sub.items - LEAST(COALESCE(sub.discount, 0), sub.items) + sub.postage) AS revenue
FROM (
  SELECT o.created_at, o.discount, o.postage,
    COALESCE((
      SELECT ROUND(CAST(SUM(ROUND(op.quantity, 3) * (
        ROUND(IF(op.was_in_promo = 1, op.promo_price, op.price), 2) + (
          SELECT COALESCE(SUM(ROUND(IF(op.was_in_promo = 1, opt.promo_amount, opt.amount), 2)), 0)
          FROM order_product_tax opt WHERE opt.order_product_id = op.id))) AS DECIMAL(20,6)), 2)
      FROM order_product op WHERE op.order_id = o.id), 0) AS items
  FROM `order` o
  JOIN order_status os ON os.id = o.status_id
  WHERE CASE WHEN os.protected_status = 1 THEN os.code
             ELSE COALESCE(NULLIF(os.equivalent_code, ''), os.code) END
        IN ('paid', 'processing', 'sent')
) sub
GROUP BY month
ORDER BY month;
```

On the demo shop, the query returns 12 months, the first one at 235,20, and the twelve amounts add up to 113 976,00. This is the figure to compare with the back office. The dashboard has no free period, only presets (today, 7 days, 30 days, 90 days, this month, this year), so pick the preset that covers the orders you want. The result of a preset depends on the day you read it: on 3 December 2026, **This year** showed 113 740,80 on the demo shop, which is the total above minus the 235,20 of December 2025, and **30 days** showed 12 391,20, the 8 paid orders of November 2026. The sales report accepts any period and shows 113 976,00 for the same twelve months, with the paid-orders switch on. The split between the months is not the same on every install: two fresh installs gave a best month of 23 989,20 and of 24 116,40, with the same total. Compare the total, not a month.

Add `AND o.created_at >= '2026-01-01' AND o.created_at < '2027-01-01'` to the inner `WHERE` to limit the period. There is no index on `order.created_at`: the query reads every order of the statuses it keeps, which is instant on a demo and worth watching on a shop with hundreds of thousands of orders (see [Performance](#performance)).

### Best sellers

```sql
SELECT op.product_ref,
       SUM(op.quantity)                                                      AS units,
       SUM(op.quantity * IF(op.was_in_promo = 1, op.promo_price, op.price)) AS revenue_excl_tax
FROM order_product op
GROUP BY op.product_ref
ORDER BY units DESC, op.product_ref
LIMIT 5;
```

This is the definition of the best sellers of the back office: **every order, whatever its status, excluding taxes**, grouped by product reference. On the demo shop, `PROD007` comes first with 21 units and 23 520 excluding taxes. Because of the status and the taxes, **these amounts do not add up to the revenue above**: do not put the two in the same total.

To rank on the orders that earned revenue only, join `order` and `order_status` with the `WHERE` of the first query. The ranking then changes: on the demo, `PROD013` comes first with 21 units, `PROD007` is no longer in the first five.

### Best customers

```sql
SELECT sub.customer_id, COUNT(*) AS orders, SUM(sub.items - LEAST(COALESCE(sub.discount, 0), sub.items) + sub.postage) AS total
FROM (
  SELECT o.customer_id, o.discount, o.postage,
    COALESCE((
      SELECT ROUND(CAST(SUM(ROUND(op.quantity, 3) * (
        ROUND(IF(op.was_in_promo = 1, op.promo_price, op.price), 2) + (
          SELECT COALESCE(SUM(ROUND(IF(op.was_in_promo = 1, opt.promo_amount, opt.amount), 2)), 0)
          FROM order_product_tax opt WHERE opt.order_product_id = op.id))) AS DECIMAL(20,6)), 2)
      FROM order_product op WHERE op.order_id = o.id), 0) AS items
  FROM `order` o
  JOIN order_status os ON os.id = o.status_id
  WHERE CASE WHEN os.protected_status = 1 THEN os.code
             ELSE COALESCE(NULLIF(os.equivalent_code, ''), os.code) END
        IN ('paid', 'processing', 'sent')
) sub
GROUP BY sub.customer_id
ORDER BY total DESC, sub.customer_id
LIMIT 5;
```

On the demo: customer 6 (25 812,00), 3 (23 392,80), 8 (18 201,60), 4 (16 584,00) and 7 (5 961,60). The query returns identifiers, not names, so that the account does not need to read `customer`; the BI tool can join a name if you granted it.

### Revenue by category

```sql
SELECT COALESCE(
         (SELECT ci.title FROM category_i18n ci
          WHERE ci.id = pc.category_id AND ci.locale = 'en_US' AND ci.title <> ''),
         (SELECT MIN(ci.title) FROM category_i18n ci
          WHERE ci.id = pc.category_id AND ci.title <> '')) AS category,
       SUM(op.quantity * IF(op.was_in_promo = 1, op.promo_price, op.price)) AS revenue_excl_tax
FROM order_product op
JOIN `order` o        ON o.id = op.order_id
JOIN order_status os  ON os.id = o.status_id
JOIN product p        ON p.ref = op.product_ref
JOIN product_category pc ON pc.product_id = p.id AND pc.default_category = 1
WHERE CASE WHEN os.protected_status = 1 THEN os.code
           ELSE COALESCE(NULLIF(os.equivalent_code, ''), os.code) END
      IN ('paid', 'processing', 'sent')
GROUP BY pc.category_id
ORDER BY revenue_excl_tax DESC;
```

On the demo: Sofas 49 365, Chairs 22 146, Armchairs 21 882, Stools 1 587, excluding taxes.

The title is read in `en_US`; replace it with the language of your back office. A category without a title in that language takes its title in another language, as the sales report does, so that its sales are never dropped.

This is the version **excluding taxes**. It counts a product in its **default category only**, and it does not group subcategories under their parent. A product deleted since the order has no line in `product`, so its sales are missing from the result: count them with a `LEFT JOIN` if you need them (the demo has none). The service lines (a gift wrapping) are missing too: the sales report shows them apart, under Services.

The sales report of the back office shows the sales by category **including taxes**. To get its figures, use the same query with the line total of the revenue queries (here for the default rounding mode; for the other mode, see the replacement above):

```sql
SELECT COALESCE(
         (SELECT ci.title FROM category_i18n ci
          WHERE ci.id = pc.category_id AND ci.locale = 'en_US' AND ci.title <> ''),
         (SELECT MIN(ci.title) FROM category_i18n ci
          WHERE ci.id = pc.category_id AND ci.title <> '')) AS category,
       SUM(ROUND(op.quantity, 3) * (
         ROUND(IF(op.was_in_promo = 1, op.promo_price, op.price), 2) + (
           SELECT COALESCE(SUM(ROUND(IF(op.was_in_promo = 1, opt.promo_amount, opt.amount), 2)), 0)
           FROM order_product_tax opt WHERE opt.order_product_id = op.id))) AS revenue_incl_tax
FROM order_product op
JOIN `order` o        ON o.id = op.order_id
JOIN order_status os  ON os.id = o.status_id
JOIN product p        ON p.ref = op.product_ref
JOIN product_category pc ON pc.product_id = p.id AND pc.default_category = 1
WHERE CASE WHEN os.protected_status = 1 THEN os.code
           ELSE COALESCE(NULLIF(os.equivalent_code, ''), os.code) END
      IN ('paid', 'processing', 'sent')
GROUP BY pc.category_id
ORDER BY revenue_incl_tax DESC;
```

On the demo: Sofas 59 238, Chairs 26 575,20, Armchairs 26 258,40, Stools 1 904,40, the figures of the report for the categories that hold the products. The report also adds each subcategory to its parent (Living Room 85 496,40, Dining Room 28 479,60): do that roll-up in the BI tool. The query is exact when every line is a whole number of cents. For lines sold by weight, the report moves the cents that the rounding of an order adds onto one of its lines, so the figure of a category can differ by a few cents, and it counts services and bundle components on rules of their own.

## The traps of the data model

- **The amount of an order is computed, not stored.** An order has no total column. The total is the sum of its lines with their taxes, rounded by the rule the order was placed under, minus `discount` (nullable: a `NULL` discount makes the whole expression `NULL`, and `SUM` then drops the order while `COUNT(*)` keeps it), plus `postage`. Do not add `price` and `postage` yourself: the result differs from the invoice.
- **Rounding depends on the order.** A shop that changed its rounding rule keeps a marker on the last order placed under each former rule (`last_legacy_rounding_order_id`, `last_sum_of_roundings_order_id`, `last_float_line_rounding_order_id`, `last_text_promo_price_order_id`), and the core adds a `CASE` branch per marker (`Thelia\Domain\Order\Sql\OrderAmountSql`), and so does the dashboard of the back-office theme (`OrderFilters`, `OrderRoundingRule`). They are rows of the `config` table, which `bi_reader` cannot read. The demo shop has none, so the queries above do not show them. If your shop has one, read those classes and reproduce the branches, or the revenue of the old orders will be off by cents.
- **The revenue statuses are codes, not names.** A status counts when its code is `paid`, `processing` or `sent`, or when it is a custom status whose equivalent code is one of them. The demo has 8 statuses, six protected ones and two custom ones.
- **Best sellers and revenue do not use the same orders.** See above: all statuses and excluding taxes for the first, three statuses and including taxes for the second.
- **`order` is a reserved word.** Write it between backticks in every query, as above. The expression of the back office does not, and breaks in another tool.
- **MariaDB limits correlated subqueries.** It passes the outer row down through one level of derived table only. That is why the queries wrap the expression in a single derived table (`sub`): adding a second level makes the query fail on MariaDB.
- **Lines of a deleted product** keep their title and reference but no longer join to `product`.

## Example: a chart in Metabase

The steps below were run on Metabase 0.52 against the demo shop.

1. Start Metabase, for example `docker run -d -p 3000:3000 --name metabase metabase/metabase:v0.52.6`, and finish its first-run screen at `http://localhost:3000`.
2. **Add a database**. The form opens on PostgreSQL: change the engine to **MySQL** (Metabase uses it for MariaDB). Fill the host of your database server, port 3306, the database name, the user `bi_reader` and its password. If Metabase runs in a container next to DDEV, attach it to the network every DDEV project joins (`docker network connect ddev_default metabase`); the host is then the database container of the project, `ddev-<project>-db`, where `<project>` is the name `ddev describe` prints.
3. Wait for the schema scan, then **New**, **SQL query**, choose the database of your shop, not the Sample Database that Metabase ships with, and paste the revenue-by-month query.
4. Run it. Metabase returns one row per month.
5. **Visualization**, choose **Line**. Metabase draws `orders` and `revenue` together, on two axes. Open the chart settings (the gear next to **Visualization**), and in **Y-axis** remove `orders`, so that the dimension is `month` and the only metric is `revenue`. **Save** the question.

The question result has the same 12 months as the table of the query. To go further, add the question to a dashboard and set a filter on the date.

## Performance

- Run the BI tool on a replica or a copy, and schedule heavy refreshes outside opening hours.
- The monthly revenue reads every order of the revenue statuses through `idx_order_status_id`, then the lines through `idx_order_product_order_id` and the tax rows through the index on `order_product_tax`. There is no index on `order.created_at`, so a date filter does not narrow the scan: on a large shop, add an index on your replica only, never on the production table without your own review.
- The best sellers query reads the whole `order_product` table (no filter, no index used). Limit it with a date join on `order` for a large shop.
- Let the BI tool cache the results: the figures of past months do not change.

`EXPLAIN` on the demo shop (MariaDB 10.11), to show what to expect:

| Query | Plan |
|---|---|
| Revenue by month, best customers | `order_status` read in full (8 rows), then `order` by `idx_order_status_id`; the lines and the tax rows are read by one lookup per order |
| Best sellers | `order_product` read in full (161 rows), with a temporary table and a sort |
| Revenue by category | `order_status` read in full, then every other table by an index |

Only the small `order_status` table is read in full by the revenue queries. The cost on a large shop is the one lookup per order, not a scan.

## Through the API

When you cannot, or do not want to, open the database, the admin API returns the same orders as JSON:

```shell
GET /api/admin/orders
GET /api/admin/orders/{id}
GET /api/admin/products
GET /api/admin/customers
```

The administrator who authenticates needs the `view` access on the matching resource (orders, products, customers); a resource the administrator cannot read answers 403. How to log in and refresh a token is in [Authentication](../api/authentication.md), and how to filter, sort and page the collections is in [Filters and pagination](../api/filters.md).

The resources return orders, products and customers, not totals: the tool sums them itself, so a revenue over a year means paging through every order. For anything beyond a lookup, prefer the database access. (The resources were read in the code; no call was made against a running shop for this page.)

## What this page does not guarantee

- **The tables can change between minor versions.** Only a patch release of the same line keeps them as they are; read the upgrade notes before you upgrade a shop a BI tool reads.
- **The monthly split varies between installs.** The totals, the best sellers, the best customers and the categories were reproduced on a fresh `bin/install --with-demo`; the revenue of the middle months was not identical on two installs.
- **`OrderFilters`, `OrderRoundingRule`, `OrderRepository::getRevenue()` and `ProductRepository::findTopSellers()` ship with the back-office theme (`default-twig`), not with the core.** The core side of the rules is `Order::getTotalAmount()` and `OrderAmountSql`.
- **Rounding of sums was checked on one line, not on a shop.** The variant above was run on the 1 250 g example (18,50) and not on orders placed in that mode; the demo shop runs the default mode.
- **The revenue was compared with the dashboard screen and with the methods it calls.** On the demo shop, `OrderRepository::getRevenue()` returns 113 976,00 over 53 orders and `ProductRepository::findTopSellers()` returns the same five products as the best sellers query. The screen offers presets only, so only the **This year** and **30 days** presets were read on it (figures above); the twelve months as a whole are compared with the sales report.
- **The category figures were compared with the sales report's calculator on the demo shop**, for the version including taxes and the categories that hold the products. Lines sold by weight, services and bundle components were not compared.
- **The Metabase steps were played screen by screen, on a copy of the demo database.** They ran in a browser on Metabase 0.52.6 with the `bi_reader` account, up to the saved question, which shows the line of the 12 months. The host name of a DDEV database container (step 2) was not tried: the test used a Docker network of its own.
- **Shops with rounding markers** are not covered by a tested query.
