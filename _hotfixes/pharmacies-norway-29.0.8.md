---
title: "Pharmacies hotfixes - 29.0.8 Norway, Release date December 15, 2026 - Hotfixes"
product: Pharmacies
version: "29.0.8"
subproduct: Norway
minor_version: "29.0"
date: 2026-12-15 00:00:00+00:00
order: 45
guid: ce01168626f04b1611b959d84ec941f3ee5e3126
---

<strong>89704 Farmalogg Authentication (NPF-94)</strong>
<ul><li>Import Farmalogg data with bearer token authentication. Farmalogg stops accepting a user name and password on 1 February 2027.</li><li>The Eik Setup page has a new Farmalogg V2 group. Turn on Use Farmalogg V2, then enter the Farmalogg V2 URL, token URL, scope, client ID, and client secret. The client secret is stored encrypted and isn't shown again after you save it. Choose Test Farmalogg V2 Connection to check your settings without importing anything.</li><li>When Use Farmalogg V2 is on, the Farmalogg Import page shows the V2 URL from Eik Setup and gets a token for you when you load. When it's off, the import works as before.</li></ul>
<strong>92057 Update SQL migration support for LS Central 29</strong>
<ul><li>The Update SQL scripts now support migrating Norwegian pharmacy data from LS Central 14 to LS Central 29 and later, including the new Business Central 29 table structure.</li><li><b>Extension fields are now migrated correctly into the main tables:</b></li><li>  ◦ Incompatible data is detected and reported. Tables with values that cannot be safely converted are skipped, while unsupported individual columns are excluded without skipping the entire table.</li><li>  ◦ Failed or interrupted migrations can be resumed without losing previously migrated data.</li><li>  ◦ A new Force Re-migration option allows restarting the entire migration from scratch.</li><li><b>Action required by partners:</b></li><li>  ◦ Use the updated scripts and run Bootstrap.sql before starting a new migration.</li><li>  ◦ Ensure the target database has a BC user matching the SQL login.</li><li>  ◦ Review README.txt before running the scripts. <b>First migration and Force Re-migration replace data in the target tables.</b></li></ul>
