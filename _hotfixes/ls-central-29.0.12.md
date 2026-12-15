---
title: "LS Central hotfixes - 29.0.12, Release date December 15, 2026 - Hotfixes"
product: LS Central
version: "29.0.12"
subproduct: 
minor_version: "29.0"
date: 2026-12-15 00:00:00+00:00
order: 1
guid: 59f1037dda597e7eb6ec487d9e58505b52dd3721
---

<strong>89682 Edit Order line split posts extra Rounding Account G/L line (Prepayment Invoices = On)</strong>
<ul><li>Edit a customer order that's already paid without getting an extra rounding line. When you replace an item on a customer order with a finalised payment, the new sales order no longer gets a bogus Invoice Rounding line (for example −87.50) on the customer posting group's invoice rounding account. This applies to sales orders created by the scheduler.</li><li><b>Action required by partners:</b></li><li>  ◦ None.</li></ul>
<strong>91130 Refund transactions are orphaned after POS Logoff</strong>
<ul><li>Details not available.</li></ul>
<strong>91177 The QR code and barcode now print on gift receipts and customer order receipts when the POS language is not English</strong>
<ul><li>Previously, when the POS staff language was a language that translates barcode type names, such as Spanish or Croatian, the gift receipt and the customer order receipt did not print the receipt barcode.The sales receipt was not affected.</li><li>The POS Terminal's Print Receipt BC Type, for example QRCODE, was sent to the printer as its translated name, such as <b>Código QR</b>, which the printer did not recognise, so nothing was printed. This was fixed.</li></ul>
<strong>92127 Add Event for POS Offer Ext. Utility</strong>
<ul><li>New event <b>OnBeforeFindExtOffersOnFindAndPreCalcOffer</b> was added to <b>LSC POS Offer Ext. Utility</b> codeunit.</li></ul>
<strong>92763 LS Central 28: table pop-up no longer shows "Waiting for X min." for seated tables, <#MU_AlarmTxt> is always empty</strong>
<ul><li>Show how long guests have been seated in the table pop-up again. For a seated table, the alert line reads <b>Waiting for X min.</b>or <b>Waiting for more than 1 H</b>, as it did in version 27.1.</li><li>The seating time also shows on the table button when the dining area is set to show it.</li><li><b>Action required by partners:</b></li><li>  ◦ None.</li></ul>
<strong>93069 Manager takeover with MSR Login has an issue.  If Staff is also a Member then Member functionality is also processed.</strong>
<ul><li>Details not available.</li></ul>
<strong>93293 POS cancel of a multi-tender Customer Order ends after the first refund line and leaves the rest of the prepayment unrefunded</strong>
<ul><li>Details not available.</li></ul>
<strong>93294 Post Statement posts only the shop part on the customer when a customer order deposit is split over 3+ tenders (0,00001 remainder)</strong>
<ul><li>Post the full customer order deposit on the customer when it is paid with several tenders. Statement posting could post only the shop part of the transaction on the customer when the payment total differed from the gross amount by a tiny remainder.</li><li>Posting now treats a difference within the allowed tolerance as balanced.</li><li>The tolerance is the larger of the <b>Amount Rounding Precision</b> in General Ledger Setup and the store's <b>Allowed Diff. in Trans.</b>.</li><li>This applies to positive payments on customer order transactions that are not marked as prepayment invoices.</li><li><b>Action required by partners:</b></li><li>  ◦ If your receipts can differ by a whole krona (for example, when payment lines are rounded to whole kronur), set <b>Allowed Diff. in Trans.</b> on the store, or the <b>Amount Rounding Precision</b> in General Ledger Setup, to at least 1.</li><li>  ◦ Remove any local temporary workaround for this issue after you upgrade.</li></ul>
<strong>93496 No. series table can not be replicated with web replication</strong>
<ul><li>Details not available.</li></ul>
<strong>93574 Scheduler subjob with "Move Actions" fails: Field [SystemCreatedByUserName] for Table [LSC Preaction] does not exist in the Database</strong>
<ul><li>Fix scheduler subjobs that use Move Actions failing with <b>Field [SystemCreatedByUserName] for Table [LSC Preaction] does not exist in the Database</b>.</li><li>Move Actions now sends only the stored fields of the action table, so the job runs without turning on Ignore Extra Fields.</li><li><b>Action required by partners:</b></li><li>  ◦ None.</li></ul>
