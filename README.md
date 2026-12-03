# DyaPiConnect for [Dolibarr ERP CRM](https://www.dolibarr.org)

[![ci](https://github.com/aytechnet/dyapiconnect-dolibarr/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aytechnet/dyapiconnect-dolibarr/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/aytechnet/dyapiconnect-dolibarr)](https://github.com/aytechnet/dyapiconnect-dolibarr/releases)
[![PHP 7.4–8.4](https://img.shields.io/badge/PHP-7.4%E2%80%938.4-777BB4?logo=php&logoColor=white)](https://github.com/aytechnet/dyapiconnect-dolibarr/actions/workflows/ci.yml)
[![Dolibarr ≥ 18.0](https://img.shields.io/badge/Dolibarr-%E2%89%A5%2018.0-263c5c)](https://www.dolibarr.org)
[![License: GPL-3.0](https://img.shields.io/github/license/aytechnet/dyapiconnect-dolibarr)](https://github.com/aytechnet/dyapiconnect-dolibarr/blob/main/COPYING)

DyaPiConnect links your Dolibarr to the [DyaPi](https://dyapi.io) micro-services, which interconnect
your e-commerce / booking software with Dolibarr and other platforms.

## E-commerce ↔ Dolibarr

Synchronise orders, invoices, shipments, stock and payments between Dolibarr and an e-commerce
(PrestaShop, WooCommerce, Shopify…).
Pick a setup mode (Minimalist, Propale, Invoice, E-Commerce) to pre-activate the right Dolibarr modules.

## French electronic invoicing (Factur-X)

When a customer invoice is validated, DyaPiConnect asks DyaPi to turn its PDF into a conformant
**Factur-X (PDF/A-3, EN 16931)** invoice and stores it back in the invoice. The seller identity
(company name, SIREN/SIRET, VAT, address, bank IBAN) is sourced automatically from your Dolibarr at
registration and kept in sync — you manage it in Dolibarr, never twice.

- **Sending**: DyaPi transmits the invoice to the certified platform (PA, formerly PDP), or to
  **Chorus Pro** for the public sector. A transmitted invoice is legally immutable: the module prevents
  deleting, un-validating or modifying it in Dolibarr.
- **Receiving**: supplier invoices received by the platform arrive as drafts in Dolibarr. Validating
  the draft is the acceptance, and DyaPi reports the "approved" status back to the platform; deleting
  the draft makes the invoice transferable again.

French mandate: reception required for every company since 1 September 2026; sending required for
large and mid-sized companies since the same date, for SMEs and micro-companies on 1 September 2027.

## Privacy

Your DyaPi identifiers (API key, secret) stay on this server and are never displayed. Connect with
**Link to my DyaPi account** from the module setup page: you sign in on DyaPi and confirm the link.

## Installation

Requirements: Dolibarr ≥ 18.0, PHP ≥ 7.1.

1. In Dolibarr, open **Setup → Modules/Applications → Deploy/install external app** and upload the
   module zip.
2. Enable **DyaPiConnect** in the module list.
3. On the module setup page, click **Link to my DyaPi account**.
4. Recommended: enable the Dolibarr **Scheduled jobs** module and run it every 5 minutes (see below).

### Scheduled jobs (recommended, from 1.0.3)

DyaPiConnect tells DyaPi right away when an invoice, an order, a product or a stock changes. If DyaPi
cannot be reached at that moment, the change waits in a journal, and the scheduled job
**DyaPiConnect journal resend** sends it again every 5 minutes. Without scheduled jobs, the change is
only sent along with the next change in Dolibarr, which can be hours later on a quiet day.

1. Enable the **Scheduled jobs** module (*Setup → Modules/Applications*).
2. Open its setup page: it shows the command line (*Command line to check and launch qualified cron
   jobs*) or the URL to call. Add the command to the server crontab every 5 minutes, or call the URL
   from an external cron service.
3. Check that **DyaPiConnect journal resend** is listed and enabled in *Tools → Scheduled jobs*.
   On an installation upgraded from 1.0.2 or older, the job is added when you click **Manage on
   DyaPi** once on the module setup page (or when the module is disabled and enabled again).

## Translations

Translations can be completed by editing the files in the *langs* directory.

## Licenses

### Main code

GPLv3. See file COPYING for more information.

### Documentation

All texts and readmes are licensed under GFDL.

Publisher: [Aytechnet](https://www.aytechnet.fr/).
