---
title: "Voyado Integration hotfixes - 29.0.1, Release date December 18, 2026 - Hotfixes"
product: Voyado Integration
version: "29.0.1"
subproduct: 
minor_version: "29.0"
date: 2026-12-18 00:00:00+00:00
order: 88
guid: e967f6a17b81acf44a3dabd655aa27bb37f6a582
---

<strong>93148 Voyado background sessions keep running in POS and slow transaction posting (up to 20-30s)</strong>
<ul><li>Posting a POS transaction could take up to 30 seconds when Voyado is enabled. This happened because Voyado background sessions kept running after the POS closed, and retry processing held locks while it waited for Voyado. Background sessions now stop when they are no longer needed, and no locks are held during Voyado calls.</li><li>Two new fields on the <b>Voyado Integration Setup</b> page:</li><li>  ◦ <b>Send Receipts in Background:</b> posting no longer waits for Voyado, because the receipt is sent by the retry background session. If no retry session is running for the terminal, the receipt is sent during posting as before. This field requires <b>Retry Action Enabled.</b></li><li>  ◦ <b>HTTP Timeout (Sec.):</b> sets how long to wait for Voyado to respond. 0 uses the platform default. Changes take effect after the POS restarts.</li><li>Receipts that still fail after the maximum number of retry attempts are no longer deleted. They are kept with the status <b>Failed</b>, and you can resend them with <b>Process</b> on the <b>Retry Actions</b> page.</li><li><b>Action required by partners:</b></li><li>  ◦ Restart the service tier after the upgrade, to end background sessions started by the previous version.</li></ul>
