---
title: "Shopify BC Connector hotfixes - 29.0.6 Shopify BC Connector, Release date December 8, 2026 - Hotfixes"
product: Shopify BC Connector
version: "29.0.6"
subproduct: Shopify BC Connector
minor_version: "29.0"
date: 2026-12-08 00:00:00+00:00
order: 67
guid: 016f81330f17e1a7322618950809c29ad1a2715f
---

<strong>92743 Shopify and Customer Orders - bug when cancelling a line at POS level</strong>
<ul><li>Cancel or short-pick a line of a web or Shopify click and collect order in the picking panel, and the order's pre-authorization now drops with it.</li><li>When you collect the order at the POS, the unused amount is no longer paid out or refunded, and Shopify shows the order as fully paid with the right total.</li><li>Pre-authorizations that were not used in full are released when the order is posted.</li><li>Shopify also gets a final capture when the last capture is below the authorization, and a failed capture now shows the reason from Shopify.</li><li><b>Action required by partners:</b></li><li>  ◦ None. Subscribe to the new event OnAfterReleaseUnusedWebPreAuthorization if your payment provider needs to void the unused pre-authorization.</li></ul>
<strong>93332 Problem with multi line Attribute syncing to Shopify</strong>
<ul><li><p>Sync item attributes to Shopify metafields that use the multi-line text type. Before, the sync failed for these attributes. Now the attribute text arrives in Shopify as is.</p></li><li><b>Action required by partners:</b></li><li>  ◦ None.</li></ul>
<strong>93442 Shopify BC Connector – "Send Translation" fails to translate if Item has Variants</strong>
<ul><li><p>Send translations for all your products in the Shopify BC Connector. Previously, <b>Send Translation</b> on a Shopify language translated only the first 240 products, and the rest were left untranslated without any message. Every product is now translated.</p></li><li><p>If Shopify rejects a request or returns no translatable data, <b>Send Translation</b> now shows an error with Shopify's message, so you know the run is incomplete. This fix applies to the Shopify BC Connector, not the Shopify translation page in core LS Central.</p></li><li><b>Action required by partners:</b></li><li>  ◦ None. If some products are still missing translations from an earlier run, run <b>Send Translation</b> again.</li></ul>
<strong>93451 LS Central Shopify to BC Connector - Customer order creation via job queue</strong>
<ul><li><p>Fix the Shopify order scheduler job failing with <b>The record in table Scheduler Replication Counter already exists.</b> When the job is not tied to a single shop, it now processes orders for each shop, and it can run repeatedly without errors.</p></li></ul>
