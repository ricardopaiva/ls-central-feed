---
title: "Pharmacies hotfixes - 29.0.7 Norway, Release date December 2, 2026 - Hotfixes"
product: Pharmacies
version: "29.0.7"
subproduct: Norway
minor_version: "29.0"
date: 2026-12-02 00:00:00+00:00
order: 38
guid: fc2a37f4d1408458b7bb0a6bedf012dc2fc0b8ea
---

<strong>91111 Fix decimal conversion error when downloading ePrescriptions (Norway)</strong>
<ul><li>Downloading the prescription list or a prescription no longer fails with <b>The value '5.050.901' can't be evaluated into type Decimal</b> when a prescription has a large quantity (for example 5050901).</li><li>The pack count and quantity are now read as numbers directly, so the result no longer depends on the user's region or thousands-separator settings.</li><li>Applies to the prescription list download (No. of Packs) and the prescription download (Quantity and No. of Packs).</li></ul>
