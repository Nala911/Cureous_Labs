# Zoho Creator Pending Sync Queue

> **Status:** Pending Zoho Creator sync — apply sections 1 through 3 in order.

---

## 1. Form Builder & Schema Changes
- [ ] **Form `Mark_Deployments_Billed` -> Delete `Invoice_Notes` & `Invoice_Reference`**.
- [ ] **Form `Mark_Deployments_Billed` -> Verify `Billing_Action`** (`Dropdown` with static choices: `"Mark as Billed"`, `"Dry Run"`, `"Create Draft Invoice"`; Default: `"Mark as Billed"`).

---

## 2. Standalone Functions (`Workflows -> Functions`)
- [ ] **Update `validate_mark_billed_usages`** (Namespace: `Default`, Return: `map`, Args: `list deployment_ids, string usages_text, int customer_id, date invoice_date, string billing_action`) -> [validate_mark_billed_usages.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/validate_mark_billed_usages.deluge)
- [ ] **Update `generate_mark_billed_usages`** (Namespace: `Default`, Return: `map`, Args: `list deployment_ids, string existing_usages_text, int customer_id, date invoice_date, string billing_action`) -> [generate_mark_billed_usages.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/generate_mark_billed_usages.deluge)
- [ ] **Update `handle_mark_deployments_billed`** (Namespace: `Default`, Return: `string`, Args: `list deployment_ids, string billing_action, string usages_text, date invoice_date`) -> [handle_mark_deployments_billed.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/handle_mark_deployments_billed.deluge)

---

## 3. Form & Stateless Workflows (`Application IDE / Form Workflows`)
*(Confirm every `2_1`–`2_7` trigger in Creator is attached to **On User Input**, not **On Update**.)*
- [ ] [1_Mark_Deployments_Billed_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/1_Mark_Deployments_Billed_onload.deluge)
- [ ] [2_1_Mark_Deployments_Billed_onuserinput_customer.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_1_Mark_Deployments_Billed_onuserinput_customer.deluge)
- [ ] [2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge)
- [ ] [2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge)
- [ ] [2_4_Mark_Deployments_Billed_onuserinput_deployments.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_4_Mark_Deployments_Billed_onuserinput_deployments.deluge)
- [ ] [2_5_Mark_Deployments_Billed_onuserinput_billing_action.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_5_Mark_Deployments_Billed_onuserinput_billing_action.deluge)
- [ ] [2_6_Mark_Deployments_Billed_onuserinput_device_usages.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_6_Mark_Deployments_Billed_onuserinput_device_usages.deluge)
- [ ] [2_7_Mark_Deployments_Billed_onuserinput_invoice_date.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_7_Mark_Deployments_Billed_onuserinput_invoice_date.deluge)
- [ ] *(Delete workflow in Creator)* `Invoice_Notes` -> On User Input (`2_8_Mark_Deployments_Billed_onuserinput_invoice_notes` removed).
- [ ] [5_1_Mark_Deployments_Billed_onclick_submit.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/5_1_Mark_Deployments_Billed_onclick_submit.deluge)

---

## 4. Report Custom Actions & Schedules
*No pending report custom action or schedule updates.*
