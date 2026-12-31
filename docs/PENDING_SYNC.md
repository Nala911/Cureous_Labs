# Zoho Creator Pending Sync Queue

> **Status:** Pending sync — 8 form schema additions/updates (incl. 3 new forms), 7 new standalone functions + 10 standalone function updates, 56 form/stateless workflow additions & updates, and 11 report custom action additions/updates in Zoho Creator.

---

## 1. Form Builder & Schema Additions / Updates
- [ ] `Billing_Logs` -> `Invoice_Source` (Dropdown): Add choice `"Waived / Settled Zero"`
- [ ] `Mark_Deployments_Billed`:
  - Add Decision Box `Select All?` (`Select_All`, Default `false`) next to `Show_Due_Only`
  - Add optional `Single Line` field `Manual Invoice Ref` (`Manual_Invoice_Ref`) next to `Invoice_Date`
- [ ] `Close_Deployments`: Add Decision Box `Proceed to Billing?` (`Proceed_To_Billing`, Default `false`) below `Device_Condition`
- [ ] `Product_Models`: Add optional `Number` field `Standard Warranty Months` (`Standard_Warranty_Months`, default `12`) and optional `Currency` field `Annual CAMC Rate` (`Annual_CAMC_Rate`, e.g., `20000` for Eturnal One, `15000` for Altern4)
- [ ] `Devices`:
  - Add choice `"Sold"` to `Device_State` (Dropdown)
  - Add `Date` fields `Sale Date` (`Sale_Date`), `Warranty End Date` (`Warranty_End_Date`), and `Coverage Valid Till` (`Coverage_Valid_Till`)
  - Add `Formula` field (`Text`) `Coverage Status` (`Coverage_Status`) with expression: `if(Device_State != "Sold", "", if(Coverage_Valid_Till < zoho.currentdate, "Expired", if(Warranty_End_Date != null && Coverage_Valid_Till <= Warranty_End_Date, "Active (Standard Warranty)", "Active (Extended CAMC)")))`
  - *(Update `Update_Device_Custody.Select_Devices` Native Lookup Filter to also exclude `Device_State == "Sold"`)*
- [ ] **Create Primary Form `Warranty & CAMC` (`Warranty_CAMC`)** *(Default Report: `All_Warranty_CAMC`)*:
  - `Customer` (`Lookup -> Customers` `Customer_Name`, Mandatory)
  - `Coverage_Type` (`Dropdown`: `"Standard Warranty"`, `"Extended CAMC"`, Mandatory)
  - `Control_Unit` (`Lookup -> Devices` `Serial_Number`)
  - `Overlay` (`Lookup -> Devices` `Serial_Number`)
  - `Sale_Date` (`Date`)
  - `Start_Date` (`Date`, Mandatory)
  - `Duration_Years` (`Decimal`)
  - `End_Date` (`Date`, Mandatory)
  - `CAMC_Annual_Rate` (`Currency`)
  - `GST_Percent` (`Decimal`)
  - `GST_Amount` (`Currency`)
  - `Total_Amount` (`Currency`)
  - `Invoice_Ref` (`Single Line`)
  - `Coverage_Summary` (`Single Line`)
  - `Notes` (`Multi Line`)
  - `Return_Report` (`Single Line`)
  - `Bulk_Mode` (`Decision Box`, default `false`)
- [ ] **Create Stateless Form `Sell Devices` (`Sell_Devices`)** *(2-column full-width layout: `Sale_Rows` side-by-side with `Validation` Rich Text)*:
  - `Customer` (`Lookup -> Customers` `Customer_Name`, Mandatory)
  - `Select_Control_Units` (`Lookup -> Devices` `Serial_Number`, Multi-Select; filter `Device_Type == "Control Unit" && Device_Stage == "6 - Ready Condition" && (Device_State == "Available in Stock" || Device_State == "Idle with Customer")`)
  - `Select_Overlays` (`Lookup -> Devices` `Serial_Number`, Multi-Select; filter `Device_Type == "Overlay" && Device_Stage == "6 - Ready Condition" && (Device_State == "Available in Stock" || Device_State == "Idle with Customer")`)
  - `Sale_Rows` (`Multi Line`)
  - `Validation` (`Rich Text`)
  - `Return_Report` (`Single Line`)
- [ ] **Create Stateless Form `Extend CAMC` (`Extend_CAMC`)** *(2-column full-width layout: `CAMC_Rows` side-by-side with `Validation` Rich Text)*:
  - `Customer` (`Lookup -> Customers` `Customer_Name`, Mandatory)
  - `Select_Control_Units` (`Lookup -> Devices` `Serial_Number`, Multi-Select; filter `Device_Type == "Control Unit" && Device_State == "Sold"`)
  - `Select_Overlays` (`Lookup -> Devices` `Serial_Number`, Multi-Select; filter `Device_Type == "Overlay" && Device_State == "Sold"`)
  - `CAMC_Rows` (`Multi Line`)
  - `Validation` (`Rich Text`)
  - `Return_Report` (`Single Line`)

---

## 2. Standalone Functions (`Workflows -> Functions`)
- [ ] `get_default_office`: [get_default_office.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/get_default_office.deluge)
- [ ] `validate_bulk_device_rows`: [validate_bulk_device_rows.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/validate_bulk_device_rows.deluge)
- [ ] `handle_bulk_deploy_devices`: [handle_bulk_deploy_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/handle_bulk_deploy_devices.deluge)
- [ ] `handle_swap_devices`: [handle_swap_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/handle_swap_devices.deluge)
- [ ] `validate_mark_billed_usages`: [validate_mark_billed_usages.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/validate_mark_billed_usages.deluge)
- [ ] `handle_mark_deployments_billed` *(Updated Arguments: `list deployment_ids, string billing_mode, string billing_action, string usages_text, date invoice_date, string manual_invoice_ref`)*: [handle_mark_deployments_billed.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/handle_mark_deployments_billed.deluge)
- [ ] `handle_update_device_custody`: [handle_update_device_custody.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/handle_update_device_custody.deluge)
- [ ] `fetch_books_customer_profile`: [fetch_books_customer_profile.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/fetch_books_customer_profile.deluge)
- [ ] `get_swap_device_choices`: [get_swap_device_choices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/get_swap_device_choices.deluge)
- [ ] `resolve_rental_item`: [resolve_rental_item.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/resolve_rental_item.deluge)
- [ ] **NEW** `recompute_device_warranty` *(Namespace: `Default`, Return Type: `string`, Arguments: `list device_ids`)*: [recompute_device_warranty.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/recompute_device_warranty.deluge)
- [ ] **NEW** `validate_sell_device_rows` *(Namespace: `Default`, Return Type: `map`, Arguments: `string sale_rows_text, int customer_id`)*: [validate_sell_device_rows.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/validate_sell_device_rows.deluge)
- [ ] **NEW** `generate_sell_device_rows` *(Namespace: `Default`, Return Type: `map`, Arguments: `list cu_ids, list ov_ids, string existing_rows_text, int customer_id, bool sync_with_pickers`)*: [generate_sell_device_rows.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/generate_sell_device_rows.deluge)
- [ ] **NEW** `handle_sell_devices` *(Namespace: `Default`, Return Type: `string`, Arguments: `int customer_id, string sale_rows_text`)*: [handle_sell_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/handle_sell_devices.deluge)
- [ ] **NEW** `validate_extend_camc_rows` *(Namespace: `Default`, Return Type: `map`, Arguments: `string camc_rows_text, int customer_id`)*: [validate_extend_camc_rows.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/validate_extend_camc_rows.deluge)
- [ ] **NEW** `generate_extend_camc_rows` *(Namespace: `Default`, Return Type: `map`, Arguments: `list cu_ids, list ov_ids, string existing_rows_text, int customer_id, bool sync_with_pickers`)*: [generate_extend_camc_rows.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/generate_extend_camc_rows.deluge)
- [ ] **NEW** `handle_extend_camc` *(Namespace: `Default`, Return Type: `string`, Arguments: `int customer_id, string camc_rows_text`)*: [handle_extend_camc.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/handle_extend_camc.deluge)

---

## 3. Form & Stateless Workflows (`Application IDE / Form Workflows`)
- [ ] `Customers` -> `On Validate` (`Deleted -> On Validate`): [6_Customers_ondelete.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/02_customers/6_Customers_ondelete.deluge)
- [ ] `Devices` -> `On Load` (`Created or Edited -> Form Actions -> On Load`): [1_Devices_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/form_devices/1_Devices_onload.deluge)
- [ ] `Devices` -> `On Validate` (`Deleted -> On Validate`): [6_Devices_ondelete.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/form_devices/6_Devices_ondelete.deluge)
- [ ] `Update_Device_Stage` -> `On Load`: [1_Update_Device_Stage_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/stateless_update_stage/1_Update_Device_Stage_onload.deluge)
- [ ] `Update_Device_Stage` -> `Select_Devices` (`On User Input` — *New workflow*): [2_1_Update_Device_Stage_onuserinput_select_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/stateless_update_stage/2_1_Update_Device_Stage_onuserinput_select_devices.deluge)
- [ ] `Update_Device_Custody` -> `On Load`: [1_Update_Device_Custody_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/stateless_update_custody/1_Update_Device_Custody_onload.deluge)
- [ ] `Deployments` -> `On Load` (`Created or Edited -> On Load`): [1_Deployments_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/1_Deployments_onload.deluge)
- [ ] `Deployments` -> `Control_Unit` (`Created or Edited -> On User Input`): [2_1_Deployments_onuserinput_control_unit.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/2_1_Deployments_onuserinput_control_unit.deluge)
- [ ] `Deployments` -> `Overlay` (`Created or Edited -> On User Input`): [2_2_Deployments_onuserinput_overlay.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/2_2_Deployments_onuserinput_overlay.deluge)
- [ ] `Deployments` -> `Billing_Mode` (`Created or Edited -> On User Input`): [2_4_Deployments_onuserinput_billing_mode.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/2_4_Deployments_onuserinput_billing_mode.deluge)
- [ ] `Deployments` -> `Customer` (`Created -> On User Input`): [2_8_Deployments_onuserinput_customer.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/2_8_Deployments_onuserinput_customer.deluge)
- [ ] `Deployments` -> `Deployment_Start_Date` (`Created or Edited -> On User Input` — *New workflow*): [2_11_Deployments_onuserinput_deployment_start_date.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/2_11_Deployments_onuserinput_deployment_start_date.deluge)
- [ ] `Deployments` -> `On Validate` (`Created or Edited -> On Validate`): [3_Deployments_onvalidate.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge)
- [ ] `Close_Deployments` -> `On Load`: [1_Close_Deployments_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_close_deployments/1_Close_Deployments_onload.deluge)
- [ ] `Close_Deployments` -> `Collected` (`On User Input`): [2_1_Close_Deployments_onuserinput_collected.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_close_deployments/2_1_Close_Deployments_onuserinput_collected.deluge)
- [ ] `Close_Deployments` -> `Submit` (`On Click`): [5_1_Close_Deployments_onclick_submit.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_close_deployments/5_1_Close_Deployments_onclick_submit.deluge)
- [ ] `Swap_Devices` -> `Control_Unit` (`On User Input`): [2_2_Swap_Devices_onuserinput_control_unit.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_swap_devices/2_2_Swap_Devices_onuserinput_control_unit.deluge)
- [ ] `Swap_Devices` -> `Overlay` (`On User Input`): [2_3_Swap_Devices_onuserinput_overlay.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_swap_devices/2_3_Swap_Devices_onuserinput_overlay.deluge)
- [ ] `Swap_Devices` -> `Collected` (`On User Input`): [2_4_Swap_Devices_onuserinput_collected.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_swap_devices/2_4_Swap_Devices_onuserinput_collected.deluge)
- [ ] `Mark_Deployments_Billed` -> `On Load`: [1_Mark_Deployments_Billed_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/1_Mark_Deployments_Billed_onload.deluge)
- [ ] `Mark_Deployments_Billed` -> `Customer` (`On User Input`): [2_1_Mark_Deployments_Billed_onuserinput_customer.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_1_Mark_Deployments_Billed_onuserinput_customer.deluge)
- [ ] `Mark_Deployments_Billed` -> `Billing_Mode_Filter` (`On User Input`): [2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge)
- [ ] `Mark_Deployments_Billed` -> `Show_Due_Only` (`On User Input`): [2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge)
- [ ] `Mark_Deployments_Billed` -> `Deployments` (`On User Input`): [2_4_Mark_Deployments_Billed_onuserinput_deployments.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_4_Mark_Deployments_Billed_onuserinput_deployments.deluge)
- [ ] `Mark_Deployments_Billed` -> `Billing_Action` (`On User Input`): [2_5_Mark_Deployments_Billed_onuserinput_billing_action.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_5_Mark_Deployments_Billed_onuserinput_billing_action.deluge)
- [ ] `Mark_Deployments_Billed` -> `Select_All` (`On User Input` — *New workflow*): [2_8_Mark_Deployments_Billed_onuserinput_select_all.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_8_Mark_Deployments_Billed_onuserinput_select_all.deluge)
- [ ] `Mark_Deployments_Billed` -> `Submit` (`On Click`): [5_1_Mark_Deployments_Billed_onclick_submit.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/5_1_Mark_Deployments_Billed_onclick_submit.deluge)
- [ ] `Bulk_Deploy_Devices` -> `On Load`: [1_Bulk_Deploy_Devices_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_bulk_deploy/1_Bulk_Deploy_Devices_onload.deluge)
- [ ] `Bulk_Deploy_Devices` -> `Customer` (`On User Input`): [2_1_Bulk_Deploy_Devices_onuserinput_customer.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_bulk_deploy/2_1_Bulk_Deploy_Devices_onuserinput_customer.deluge)
- [ ] `Warranty_CAMC` -> `On Load` (`Created or Edited -> On Load`): [1_Warranty_CAMC_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/1_Warranty_CAMC_onload.deluge)
- [ ] `Warranty_CAMC` -> `Customer` (`Created -> On User Input`): [2_1_Warranty_CAMC_onuserinput_customer.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_1_Warranty_CAMC_onuserinput_customer.deluge)
- [ ] `Warranty_CAMC` -> `Coverage_Type` (`Created -> On User Input`): [2_2_Warranty_CAMC_onuserinput_coverage_type.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_2_Warranty_CAMC_onuserinput_coverage_type.deluge)
- [ ] `Warranty_CAMC` -> `Control_Unit` (`Created -> On User Input`): [2_3_Warranty_CAMC_onuserinput_control_unit.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_3_Warranty_CAMC_onuserinput_control_unit.deluge)
- [ ] `Warranty_CAMC` -> `Overlay` (`Created -> On User Input`): [2_4_Warranty_CAMC_onuserinput_overlay.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_4_Warranty_CAMC_onuserinput_overlay.deluge)
- [ ] `Warranty_CAMC` -> `Sale_Date` (`Created or Edited -> On User Input`): [2_5_Warranty_CAMC_onuserinput_sale_date.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_5_Warranty_CAMC_onuserinput_sale_date.deluge)
- [ ] `Warranty_CAMC` -> `Start_Date` (`Created or Edited -> On User Input`): [2_6_Warranty_CAMC_onuserinput_start_date.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_6_Warranty_CAMC_onuserinput_start_date.deluge)
- [ ] `Warranty_CAMC` -> `Duration_Years` (`Created or Edited -> On User Input`): [2_7_Warranty_CAMC_onuserinput_duration_years.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_7_Warranty_CAMC_onuserinput_duration_years.deluge)
- [ ] `Warranty_CAMC` -> `CAMC_Annual_Rate` (`Created or Edited -> On User Input`): [2_8_Warranty_CAMC_onuserinput_camc_annual_rate.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_8_Warranty_CAMC_onuserinput_camc_annual_rate.deluge)
- [ ] `Warranty_CAMC` -> `GST_Percent` (`Created or Edited -> On User Input`): [2_9_Warranty_CAMC_onuserinput_gst_percent.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_9_Warranty_CAMC_onuserinput_gst_percent.deluge)
- [ ] `Warranty_CAMC` -> `Bulk_Mode` (`Created -> On User Input`): [2_10_Warranty_CAMC_onuserinput_bulk_mode.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/2_10_Warranty_CAMC_onuserinput_bulk_mode.deluge)
- [ ] `Warranty_CAMC` -> `On Validate` (`Created or Edited -> On Validate`): [3_Warranty_CAMC_onvalidate.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/3_Warranty_CAMC_onvalidate.deluge)
- [ ] `Warranty_CAMC` -> `On Success` (`Created or Edited -> On Success`): [4_Warranty_CAMC_onsuccess.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/4_Warranty_CAMC_onsuccess.deluge)
- [ ] `Warranty_CAMC` -> `On Validate` (`Deleted -> On Validate`): [6_Warranty_CAMC_ondelete.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/6_Warranty_CAMC_ondelete.deluge)
- [ ] `Warranty_CAMC` -> `On Success` (`Deleted -> On Success`): [7_Warranty_CAMC_ondelete_success.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/form_warranty_camc/7_Warranty_CAMC_ondelete_success.deluge)
- [ ] `Sell_Devices` -> `On Load`: [1_Sell_Devices_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_sell_devices/1_Sell_Devices_onload.deluge)
- [ ] `Sell_Devices` -> `Customer` (`On User Input`): [2_1_Sell_Devices_onuserinput_customer.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_sell_devices/2_1_Sell_Devices_onuserinput_customer.deluge)
- [ ] `Sell_Devices` -> `Select_Control_Units` (`On User Input`): [2_2_Sell_Devices_onuserinput_select_control_units.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_sell_devices/2_2_Sell_Devices_onuserinput_select_control_units.deluge)
- [ ] `Sell_Devices` -> `Select_Overlays` (`On User Input`): [2_3_Sell_Devices_onuserinput_select_overlays.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_sell_devices/2_3_Sell_Devices_onuserinput_select_overlays.deluge)
- [ ] `Sell_Devices` -> `Sale_Rows` (`On User Input`): [2_4_Sell_Devices_onuserinput_sale_rows.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_sell_devices/2_4_Sell_Devices_onuserinput_sale_rows.deluge)
- [ ] `Sell_Devices` -> `Submit` (`On Click`): [5_1_Sell_Devices_onclick_submit.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_sell_devices/5_1_Sell_Devices_onclick_submit.deluge)
- [ ] `Extend_CAMC` -> `On Load`: [1_Extend_CAMC_onload.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_extend_camc/1_Extend_CAMC_onload.deluge)
- [ ] `Extend_CAMC` -> `Customer` (`On User Input`): [2_1_Extend_CAMC_onuserinput_customer.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_extend_camc/2_1_Extend_CAMC_onuserinput_customer.deluge)
- [ ] `Extend_CAMC` -> `Select_Control_Units` (`On User Input`): [2_2_Extend_CAMC_onuserinput_select_control_units.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_extend_camc/2_2_Extend_CAMC_onuserinput_select_control_units.deluge)
- [ ] `Extend_CAMC` -> `Select_Overlays` (`On User Input`): [2_3_Extend_CAMC_onuserinput_select_overlays.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_extend_camc/2_3_Extend_CAMC_onuserinput_select_overlays.deluge)
- [ ] `Extend_CAMC` -> `CAMC_Rows` (`On User Input`): [2_4_Extend_CAMC_onuserinput_camc_rows.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_extend_camc/2_4_Extend_CAMC_onuserinput_camc_rows.deluge)
- [ ] `Extend_CAMC` -> `Submit` (`On Click`): [5_1_Extend_CAMC_onclick_submit.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/stateless_extend_camc/5_1_Extend_CAMC_onclick_submit.deluge)

---

## 4. Report Custom Actions & Schedules
- [ ] `All_Devices` (`Deploy Devices` -> Multiple Records -> `open_deploy_devices`, Namespace: `devices_actions`): [5_3_All_Devices_customaction_open_deploy_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/report_all_devices/5_3_All_Devices_customaction_open_deploy_devices.deluge)
- [ ] `All_Deployments` (`Swap Devices` -> Multiple Records -> `open_swap_devices`, Namespace: `deployments_actions`): [5_2_All_Deployments_customaction_open_swap_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/report_all_deployments/5_2_All_Deployments_customaction_open_swap_devices.deluge)
- [ ] `All_Customers` (`Sync from Zoho Books` -> Multiple Records -> `sync_customers_from_books`, Namespace: `customers_actions`): [5_3_All_Customers_customaction_sync_books.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/02_customers/report_all_customers/5_3_All_Customers_customaction_sync_books.deluge)
- [ ] **NEW** `All_Customers` (`Sync New from Books` -> Multiple Records -> `import_new_customers`, Namespace: `customers_actions`): [5_5_All_Customers_customaction_import_new.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/02_customers/report_all_customers/5_5_All_Customers_customaction_import_new.deluge)
- [ ] `All_Rental_Items` (`Sync from Zoho Books` -> Multiple Records -> `sync_rental_items_from_books`, Namespace: `rental_items_actions`): [5_1_All_Rental_Items_customaction_sync_books.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/04_rental_items/report_all_rental_items/5_1_All_Rental_Items_customaction_sync_books.deluge)
- [ ] `All_Rental_Items` (`Sync New from Books` -> Multiple Records -> `import_new_rental_items`, Namespace: `rental_items_actions`): [5_2_All_Rental_Items_customaction_import_new.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/04_rental_items/report_all_rental_items/5_2_All_Rental_Items_customaction_import_new.deluge)
- [ ] **NEW** `All_Devices` (`Sell Devices` -> Multiple Records -> `open_sell_devices`, Namespace: `devices_actions`): [5_4_All_Devices_customaction_open_sell_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/report_all_devices/5_4_All_Devices_customaction_open_sell_devices.deluge)
- [ ] **NEW** `All_Devices` (`Extend CAMC` -> Multiple Records -> `open_extend_camc`, Namespace: `devices_actions`): [5_5_All_Devices_customaction_open_extend_camc.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/report_all_devices/5_5_All_Devices_customaction_open_extend_camc.deluge)
- [ ] **NEW** `All_Customers` (`Sell Devices` -> Single Record -> `open_sell_devices_for_customer`, Namespace: `customers_actions`): [5_4_All_Customers_customaction_open_sell_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/02_customers/report_all_customers/5_4_All_Customers_customaction_open_sell_devices.deluge)
- [ ] **NEW** `All_Warranty_CAMC` (`Sell Devices` -> Multiple Records -> `open_sell_devices_from_ledger`, Namespace: `warranty_camc_actions`): [5_1_All_Warranty_CAMC_customaction_open_sell_devices.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/report_all_warranty_camc/5_1_All_Warranty_CAMC_customaction_open_sell_devices.deluge)
- [ ] **NEW** `All_Warranty_CAMC` (`Extend CAMC` -> Multiple Records -> `open_extend_camc_from_ledger`, Namespace: `warranty_camc_actions`): [5_2_All_Warranty_CAMC_customaction_open_extend_camc.deluge](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/10_warranty_camc/report_all_warranty_camc/5_2_All_Warranty_CAMC_customaction_open_extend_camc.deluge)

---

## 5. Form Builder Field Deletions *(Run After Sections 2–4)*
*No pending field deletions.*
