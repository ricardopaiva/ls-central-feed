---
title: "Localization hotfixes - 29.0.4 Local Functionality N-America, Release date December 1, 2026 - Hotfixes"
product: Localization
version: "29.0.4"
subproduct: Local Functionality N-America
minor_version: "29.0"
date: 2026-12-01 00:00:00+00:00
order: 29
guid: b5da38d8a003f23800f0cd0e3c30a8a9da793a35
---

<strong>92081 LSC NA - POS shows "Food Stamp Amount is 0.00" at Total when Show Food Stamp on Total is disabled</strong>
<ul><li>There was an issue with the POS showing <b>Food Stamp Amount is 0.00</b> when you press Total.</li><li>  ◦ The food stamp line now appears only when Show Food Stamp on Total is turned on in the POS functionality profile and the food stamp amount is more than zero.</li></ul>
<strong>93199 LSC NA EBT - Decimal places in entry, clearer amount messages, and tax exemption following the limitation type (follow-up to 91787)</strong>
<ul><li>There was an issue with EBT payments when Decimal Places in Entry was set to 2.</li><li>  ◦ An amount you enter as 100 is now taken as 1.00, and the suggested amount pays in full when the card balance covers it. If you enter more than EBT can pay, the POS shows one clear message with the amount you entered and the amount you can pay.</li><li>  ◦ Tax exemption now follows the limitation type. Items under an EBT limitation are tax exempt, and items under an EBT Cash limitation are not, even after you change the type.</li></ul>
