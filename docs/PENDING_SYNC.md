# Zoho Creator Pending Sync Queue

> **Status:** Pending Zoho Creator sync — apply sections 1 through 3 in order.

---

## 1. Form Builder & Schema Changes
- [ ] **Form `Mark_Deployments_Billed` -> `Validation`**: Delete the `Validation` field from the form.

---

## 2. Standalone Functions (`Workflows -> Functions`)
- [ ] **Delete `get_mark_billed_preview`** (`Default` namespace): No longer needed after removing `Validation`.

---

## 3. Form & Stateless Workflows (`Application IDE / Form Workflows`)
- [ ] [1_Mark_Deployments_Billed_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/1_Mark_Deployments_Billed_onload.deluge)
- [ ] [2_1_Mark_Deployments_Billed_onuserinput_customer.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_1_Mark_Deployments_Billed_onuserinput_customer.deluge)
- [ ] [2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge)
- [ ] [2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge)
- [ ] [2_4_Mark_Deployments_Billed_onuserinput_deployments.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_4_Mark_Deployments_Billed_onuserinput_deployments.deluge)
- [ ] *(Delete workflows in Creator)* `Mark_Billed_From` -> On User Input and `Mark_Billed_To` -> On User Input (scripts removed locally).

---

## 4. Report Custom Actions & Schedules
*No pending report custom action or schedule updates.*
