---
title: Eco-design
sidebar_position: 13
---

# Eco-design

**In short.** On the demo shop, nine of the ten measured pages of the Flexy storefront transfer
between 213 and 275 KiB, 36 to 40 KiB of it JavaScript; the product page transfers 1,105 KiB.
Eight pages score A or B on the EcoIndex, the category page D and the product page C. The core
measures these pages with the EcoIndex on every change of its main branch, every night and every
release, and fails when a page gets worse than its written reference. The figures compare one version of Thelia with
another and show what weighs: they are not the footprint of a shop.

## Figures of the theme

Reference of 2026-12-02: Thelia core of that day with Flexy `a64472dbf` (development branch).
Each figure is the median of three runs; a second measure of the same code gave the same figures.

| Page | EcoIndex | Grade | DOM elements | Transferred | Requests |
|---|---|---|---|---|---|
| Home (`/`) | 80.1 | A | 282 | 220 KiB | 30 |
| Contact (`/contact`) | 79.6 | B | 301 | 213 KiB | 29 |
| Content (`/a-propos.html`) | 78.5 | B | 314 | 223 KiB | 32 |
| Search results (`/search?query=t`) | 74.7 | B | 389 | 231 KiB | 35 |
| Category (`/chairs.html`) | 53.2 | D | 927 | 275 KiB | 49 |
| Product (`/barbara-1.html`) | 57.5 | C | 596 | 1105 KiB | 53 |
| Account (`/account`) | 76.2 | B | 369 | 221 KiB | 32 |
| Addresses (`/account/addresses`) | 75.3 | B | 394 | 213 KiB | 31 |
| Orders (`/account/orders`) | 71.8 | B | 472 | 215 KiB | 32 |
| Purchase lists (`/account/purchase-lists`) | 76.7 | B | 362 | 255 KiB | 30 |

The category page has the lowest score: its product listing brings the page to 927 DOM
elements, and the EcoIndex counts the DOM three times as much as the transferred bytes and one
and a half times as much as the requests. The product page is the heaviest: about three quarters
of its weight are the five images of its gallery (see [below](#what-the-theme-does-by-default)).

The EcoIndex is a score out of 100, with a grade from A to G, computed from three quantities of
the page compared with those of a large sample of websites: its DOM elements (the building
blocks of the page: paragraphs, images, links, buttons), its requests (the files the browser
downloads) and the bytes it transfers. The three quantities are given next to the score: they
are what the theme can act on. The grade changes at 80, 70, 55, 40, 25 and 10 points: the home
page is an A by a tenth of a point, the contact page a B by less than half a point.

## What these figures do not say

- **It is not a carbon footprint.** The EcoIndex rates the page against other websites, from its
  weight, its requests and its DOM. The energy of the server, of the network and of the
  visitor's device, the hosting and the traffic of the shop are not in it. The plugin also prints
  water and greenhouse gas figures: they are the score converted by fixed factors, and are not
  published here for that reason.
- **It is not a conformance audit.** The project does not claim conformance to an eco-design
  framework such as the RGESN: none has been reviewed criterion by criterion for the theme.
- **The first screen only.** The page is measured without scrolling: an image loaded lazily lower
  in the page is not counted, as for a visitor who leaves without scrolling. The ecoindex.fr
  website scrolls to the bottom and counts it: its figure for the same page can be lower.
- **A demo shop.** Thirty products, no third-party script. A shop with a large catalogue, its own
  modules or tracking scripts has other figures.
- **Sobriety and speed are not the same goal.** They agree most of the time: fewer bytes load
  faster. They part when speed is bought with bytes: preloading the next pages, connecting early
  to a font server, or loading every image of a gallery so the next one shows at once makes the
  page feel faster and transfers more. The theme does not preload the next pages.

## What the theme does by default

Each point below names the file of the theme (`thelia-templates/flexy`) where a developer can
check it.

- **Pages rendered by the server.** A page arrives as finished HTML: no rendering framework is
  downloaded, started and fed with data in the browser. The JavaScript of the theme is Stimulus
  and its controllers, served as separate modules without a bundle (`importmap.php`); the entry
  point (`assets/app.js`) starts them and does nothing else. Turbo, which speeds up the move from
  one page to the next, is downloaded only on the pages of the checkout, the only place it is
  used.
- **A stylesheet reduced to what is used.** Tailwind reads the templates of the theme and writes
  only the classes they contain, minified for production (`src/FlexyBundle.php`,
  `src/EventListener/TailwindMinifiedBuildListener.php`).
- **Images sized for their box.** Each list, card and gallery has its own image size
  (`config/packages/liip_imagine_thelia.yaml`): a product card receives a 386 x 280 image, not
  the original photo. The resizing mode was chosen on a measure: filling the box exactly sent up
  to 113 % more bytes on the demo catalogue than fitting the image inside it. The images of the
  cards and of the product gallery are loaded only when the visitor gets near them
  (`loading="lazy"`).
- **Files sent compressed.** In production, `asset-map:compile` writes Brotli, gzip and Zstandard
  copies of the stylesheets and scripts, and the shipped `public/.htaccess` serves them to the
  browsers that accept them, without compressing again on each request.

Where the theme still falls short, as measured:

- **Fonts from the internet.** The theme loads three font families from Google Fonts, each with
  all its weights: extra requests to another domain on every first visit.
- **The product page.** The demo shop is set to serve its images in WebP, a lighter format than
  JPEG: the product cards get it, but the five gallery images of the product page arrive as JPEG,
  about 150 KB each. The first of them, the largest element of
  the page, is loaded lazily and has no dimensions, so the page moves when it arrives.

## What you can do, in order of return

1. **Cache the public pages in a shared proxy.** A page that is the same for every visitor is
   then computed once instead of once per visit: the cost moves from each request to each change
   of the catalogue. See [Reverse proxy cache](../getting-started/reverse-proxy-cache.md) and
   [Serving files from a CDN](../getting-started/cdn.md).
2. **Serve the catalogue images in WebP or AVIF.** For the same picture, these formats are
   lighter than JPEG and PNG, and the browser picks the one it supports. See
   [Image formats](./product-media.md#image-formats).
3. **Check that the files leave compressed.** The precompressed copies of the theme only help if
   the server sends them: see [Apache](../getting-started/apache-configuration.md#theme-assets) or
   [Nginx](../getting-started/nginx-configuration.md#precompressed-assets).
4. **Serve the fonts from the shop, with only the weights in use.** This removes the requests to
   another domain; the theme does not do it yet.
5. **Count what modules and third-party scripts add.** Analytics, chat, tag managers and social
   buttons are not in the demo shop and often weigh more than the theme itself: measure the shop
   with and without them.
6. **Choose the hosting.** The energy of the server and of its data centre does not show in the
   EcoIndex, which measures the page only. It is a choice of the merchant, outside Thelia.

## How the figures are measured

The eco-design measure runs in the same job as the [performance measure](./performance.md), on
the same shop and the same pages.

| | |
|---|---|
| Shop | Fresh install with the demo data (`bin/install --with-demo`): about thirty products |
| Mode | `APP_ENV=prod`, assets compiled and precompressed by `asset-map:compile` |
| Server | Apache and PHP-FPM, PHP 8.3, over HTTP/2 with TLS, with the `public/.htaccess` of the release |
| Machine | GitHub-hosted runner |
| Tool | The EcoIndex plugin of Lighthouse, `lighthouse-plugin-ecoindex-core` 7.4.2, on Lighthouse 13.6.0 through Lighthouse CI 0.16.1, in the Chrome of Puppeteer 25.16.0 |
| Browser | Desktop, 1920 x 1080, pixel ratio 1, no network or CPU throttling, empty cache at each run |
| Runs | 3 per page; a measure keeps the median of the three |
| Pages | The ten pages of `setup/audit/lighthouserc.default.yaml`, the list of the performance measure. The four account pages are measured signed in as the demo customer |

A page that redirects fails the measure: an account page measured signed out would be the
sign-in form under another name.

## Measure it yourself

On a shop of yours, or on a fresh install with the demo data, served in production:

```bash
mkdir -p /tmp/lighthouse/ecoindex
npm install --prefix /tmp/lighthouse/ecoindex @lhci/cli@0.16.1 \
  lighthouse-plugin-ecoindex-core@7.4.2 puppeteer@25.16.0

node setup/audit/lighthouse.mjs config --origin https://my-shop.test --preset ecoindex \
  --output /tmp/lighthouse/ecoindex/lighthouserc.yaml

export LIGHTHOUSE_CUSTOMER_EMAIL=test@thelia.net LIGHTHOUSE_CUSTOMER_PASSWORD=thelia
cd /tmp/lighthouse/ecoindex && ./node_modules/.bin/lhci collect --config=lighthouserc.yaml && cd -

node setup/audit/lighthouse.mjs summary --preset ecoindex --results /tmp/lighthouse/ecoindex/.lighthouseci
```

Install the plugin in the folder of the generated file and run Lighthouse CI from there:
Lighthouse loads the plugin relative to it. Use a customer of your own shop for the account
pages.

Unlike the times of the performance measure, the three quantities of the EcoIndex do not depend
on the speed of the machine: two measures of the same code on two
different runners gave the same EcoIndex to 0.01, the same DOM elements and requests, and a
weight 0.07 % apart at most (2026-12-02).

## The thresholds

`setup/audit/lighthouse-budget.json` holds the reference of each page, with its date and commit,
next to the one of the performance measure. The job fails when a median is worse than the
reference moved by the tolerance, and names the page and the metric:

| Metric | Tolerance |
|---|---|
| EcoIndex | −1 point |
| DOM elements | +5 % |
| Transferred weight | +10 % |
| Requests | +3 |

The reference is changed by hand, in a commit that says why, never from the last run.

