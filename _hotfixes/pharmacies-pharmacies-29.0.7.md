---
title: "Pharmacies hotfixes - 29.0.7 Pharmacies, Release date December 8, 2026 - Hotfixes"
product: Pharmacies
version: "29.0.7"
subproduct: Pharmacies
minor_version: "29.0"
date: 2026-12-08 00:00:00+00:00
order: 40
guid: ea117776b8040943bb8fc0561508d85c713411f6
---

<strong>91522 Fixed an issue with prescription terminal numbers longer than 10 characters</strong>
<ul><li>Terminal numbers now support up to 20 characters, preventing errors when logging in, creating, or posting prescription orders.</li><li>The following fields and procedures have been updated:</li><li>  ◦ <b>Table 10015350 "LSC PH Prescr. Order"</b>: Field <b>Terminal ID</b> is now obsolete and has been replaced by <b>Terminal No.</b>.</li><li>  ◦ <b>Table 10015390 "LSC PH Pst Prescr. Order":</b> Field <b>Terminal ID</b> is now obsolete and has been replaced by <b>Terminal No.</b>.</li><li>  ◦ <b>Table 10015620 "LSC PH Interaction Request":</b> Field <b>Terminal Code</b> is now obsolete and has been replaced by <b>Terminal No.</b>.</li><li>  ◦ <b>Codeunit 10015349 "LSC PH Session":</b> Procedure <b>GetTerminalId</b> is now obsolete and has been replaced by <b>GetTerminalNo.</b></li><li>Existing terminal numbers are automatically migrated to the new fields during the upgrade. The obsolete fields are no longer populated for new records.</li><li>Prescription order posting now uses the POS terminal number instead of the prescription terminal number. If no POS terminal number is available in the POS session, the terminal number is taken from the retail user setup.</li><li><b>Action required by partners:</b></li><li>  ◦ <b>Customizations and extensions:</b> Replace references to the obsolete <b>Terminal ID</b> and <b>Terminal Code</b> fields with <b>Terminal No.</b>, and use GetTerminalNo instead of GetTerminalId. The obsolete fields are no longer populated for new records.</li><li>  ◦ <b>Web service setup:</b> If you transfer prescription orders between databases using web services, you may need to re-run <b>LSC PH WS Default Data</b> after upgrading to include the new field. Be aware that this will overwrite any customized web service settings.</li></ul>
