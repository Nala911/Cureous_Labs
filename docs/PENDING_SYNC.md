# Zoho Creator Pending Sync Queue

> **Status:** Pending sync — apply in exact 5-stage dependency order below so all Deluge scripts compile cleanly on first save.

---

## 1. Form Builder & Schema Additions / Updates
*No pending schema additions or updates.*

---

## 2. Standalone Functions (`Workflows -> Functions`)
*No pending standalone function updates.*

---

## 3. Form & Stateless Workflows (`Application IDE / Form Workflows`)
- [ ] [`1_Mark_Deployments_Billed_onload.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/1_Mark_Deployments_Billed_onload.deluge)
- [ ] [`2_1_Mark_Deployments_Billed_onuserinput_customer.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_1_Mark_Deployments_Billed_onuserinput_customer.deluge)
- [ ] [`2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge)
- [ ] [`2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge)
- [ ] [`1_Close_Deployments_onload.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_close_deployments/1_Close_Deployments_onload.deluge)
- [ ] [`1_Update_Device_Stage_onload.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/stateless_update_stage/1_Update_Device_Stage_onload.deluge)
- [ ] [`1_Update_Device_Custody_onload.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/stateless_update_custody/1_Update_Device_Custody_onload.deluge)
- [ ] [`1_Bulk_Deploy_Devices_onload.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_bulk_deploy/1_Bulk_Deploy_Devices_onload.deluge)

---

## 4. Report Custom Actions & Schedules
- [ ] **Report `All_Deployments`** -> Multi-Record Action **`Mark as Billed`** (`deployments_actions.open_mark_deployments_billed`): [`5_3_All_Deployments_customaction_open_mark_billed.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/report_all_deployments/5_3_All_Deployments_customaction_open_mark_billed.deluge)
- [ ] **Report `All_Devices`** -> Multi-Record Action **`Deploy Devices`** (`devices_actions.open_deploy_devices`): [`5_3_All_Devices_customaction_open_deploy_devices.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/report_all_devices/5_3_All_Devices_customaction_open_deploy_devices.deluge)

---

## 5. Form Builder Field Deletions *(Run After Sections 2–4)*
- [ ] **Stateless Form `Mark_Deployments_Billed`**: Delete unused field `Filter_Cutoff_Date` (after updating Section 3 workflows).
