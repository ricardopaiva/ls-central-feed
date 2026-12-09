---
title: "Pharmacies hotfixes - 29.0.5 Pharmacies, Release date December 2, 2026 - Hotfixes"
product: Pharmacies
version: "29.0.5"
subproduct: Pharmacies
minor_version: "29.0"
date: 2026-12-02 00:00:00+00:00
order: 44
guid: 2ced2a93125753aefd1cf3a4c8f3e4fa7b43168c
---

<strong>92189 Missing handled reset in repeat</strong>
<ul><li>Before <b>OnBeforePrintAllOrderLabels</b> was called Handled, and is now reset to false, before calling the event preventing handled true from leaking between calls.</li></ul>
<strong>92534 Request: W1 - Supported way to run dispense production for a single card from AL (LS Central for pharmacies)</strong>
<ul><li>Run dispense production for a single dispense order without a user present. A new public procedure, <b>ProcessSingleOrderWithoutUI</b> in codeunit 10015650 LSC PH Disp.</li><li>  ◦ Worksh. Functions, takes a dispense order and a period. It shows no dialogs, messages, confirmations, or pages, so a job queue entry or web service can call it.</li><li>Before calling <b>ProcessSingleOrderWithoutUI</b> in codeunit LSC PH Disp. Worksh. Functions, log in a pharmacy user in codeunit LSC PH Session.</li><li>  ◦ A background session has no pharmacy user, store or terminal, and without them production can fail, for example with <b>Store Pharmacy Details for Store is missing.</b></li><li>  ◦ For example, to use the user and terminal set in Pharmacy Setup (Scheduler Pharmacy User and Scheduler Terminal No.), the procedure LoginSchedulerUserFromSetup() can be called.</li><li>The procedure returns whether production succeeded, the production batch number, the first production order number, and a result text.</li><li>  ◦ It returns false with a reason when the order is not confirmed, when the period is not valid, or when the order is already produced through the end date.</li><li>  ◦ Dispense dates are updated according to Production Date Update in Dispense Setup, as in batch production. Production from the user interface works as before.</li></ul>
