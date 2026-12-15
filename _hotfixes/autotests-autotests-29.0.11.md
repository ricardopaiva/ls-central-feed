---
title: "Autotests hotfixes - 29.0.11 Autotests, Release date December 15, 2026 - Hotfixes"
product: Autotests
version: "29.0.11"
subproduct: Autotests
minor_version: "29.0"
date: 2026-12-15 00:00:00+00:00
order: 12
guid: 256959b7180261f84027cce185e4a5d57284f334
---

<strong>89682 Edit Order line split posts extra Rounding Account G/L line (Prepayment Invoices = On)</strong>
<ul><li>Edit a customer order that's already paid without getting an extra rounding line. When you replace an item on a customer order with a finalised payment, the new sales order no longer gets a bogus Invoice Rounding line (for example −87.50) on the customer posting group's invoice rounding account. This applies to sales orders created by the scheduler.</li><li><b>Action required by partners:</b></li><li>  ◦ None.</li></ul>
<strong>91130 Refund transactions are orphaned after POS Logoff</strong>
<ul><li>Details not available.</li></ul>
<strong>92763 LS Central 28: table pop-up no longer shows "Waiting for X min." for seated tables, <#MU_AlarmTxt> is always empty</strong>
<ul><li>Show how long guests have been seated in the table pop-up again. For a seated table, the alert line reads <b>Waiting for X min.</b>or <b>Waiting for more than 1 H</b>, as it did in version 27.1.</li><li>The seating time also shows on the table button when the dining area is set to show it.</li><li><b>Action required by partners:</b></li><li>  ◦ None.</li></ul>
<strong>93293 POS cancel of a multi-tender Customer Order ends after the first refund line and leaves the rest of the prepayment unrefunded</strong>
<ul><li>Details not available.</li></ul>
<strong>93574 Scheduler subjob with "Move Actions" fails: Field [SystemCreatedByUserName] for Table [LSC Preaction] does not exist in the Database</strong>
<ul><li>Fix scheduler subjobs that use Move Actions failing with <b>Field [SystemCreatedByUserName] for Table [LSC Preaction] does not exist in the Database</b>.</li><li>Move Actions now sends only the stored fields of the action table, so the job runs without turning on Ignore Extra Fields.</li><li><b>Action required by partners:</b></li><li>  ◦ None.</li></ul>
