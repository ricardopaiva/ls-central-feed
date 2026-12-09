---
title: "Label Management hotfixes - 29.0.3 Label Management, Release date December 8, 2026 - Hotfixes"
product: Label Management
version: "29.0.3"
subproduct: Label Management
minor_version: "29.0"
date: 2026-12-08 00:00:00+00:00
order: 73
guid: ebd9a1fe3c792a912311d88612ec978440cbf9a5
---

<strong>93000 Make Label Utility events public and add RunScheduledJob facade</strong>
<ul><li>Extend how shelf label processing works. Three events are now public on the <b>LSC LBL Label Utility Events</b> codeunit, so you can subscribe to them from your own extension:</li><li>You can also now start the shelf and item label scheduler job from code by calling RunScheduledJob on the <b>LSC LBL Label Utility Publ.</b> codeunit.</li><li><b>Action required by partners:</b></li><li>  ◦ None. Labels are created exactly as before when no extension subscribes. If your extension subscribes to the old events on the internal "LSC LBL Label Utility" codeunit, move the subscription to "LSC LBL Label Utility Events". The event signatures haven't changed.</li></ul>
