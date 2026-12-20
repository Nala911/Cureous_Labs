# Zoho Creator Pending Sync Queue

> **Status:** Pending sync — apply in exact 5-stage dependency order below so all Deluge scripts compile cleanly on first save.

---

## 1. Form Builder & Schema Additions / Updates
- [ ] **Form `Deployments`**: On **`Control_Unit`** lookup, set **Set filter** to `Device_Type equals "Control Unit"` AND `Device_Stage equals "6 - Ready Condition"`; on **`Overlay`** lookup, set **Set filter** to `Device_Type equals "Overlay"` AND `Device_Stage equals "6 - Ready Condition"`.
- [ ] **Stateless Form `Bulk_Deploy_Devices`**: On **`Select_Control_Units`** lookup, set **Set filter** to `Device_Type equals "Control Unit"` AND `Device_Stage equals "6 - Ready Condition"`; on **`Select_Overlays`** lookup, set **Set filter** to `Device_Type equals "Overlay"` AND `Device_Stage equals "6 - Ready Condition"`.

---

## 2. Standalone Functions (`Workflows -> Functions`)
- [ ] `validate_mark_billed_usages` — [`validate_mark_billed_usages.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/validate_mark_billed_usages.deluge)
- [ ] `get_unonboarded_books_customers` — [`get_unonboarded_books_customers.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/get_unonboarded_books_customers.deluge)
- [ ] `get_unonboarded_books_items` — [`get_unonboarded_books_items.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/get_unonboarded_books_items.deluge)
- [ ] `get_swap_device_choices` — [`get_swap_device_choices.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/get_swap_device_choices.deluge)
- [ ] `handle_bulk_create_devices` — [`handle_bulk_create_devices.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/functions/handle_bulk_create_devices.deluge)

---

## 3. Form & Stateless Workflows (`Application IDE / Form Workflows`)
- [ ] [`1_Devices_onload.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/form_devices/1_Devices_onload.deluge)
- [ ] [`1_Deployments_onload.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/1_Deployments_onload.deluge)
- [ ] [`2_8_Deployments_onuserinput_customer.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/2_8_Deployments_onuserinput_customer.deluge)
- [ ] [`1_Mark_Deployments_Billed_onload.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/1_Mark_Deployments_Billed_onload.deluge)
- [ ] [`2_1_Mark_Deployments_Billed_onuserinput_customer.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/stateless_mark_billed/2_1_Mark_Deployments_Billed_onuserinput_customer.deluge)
- [ ] [`6_Customers_ondelete.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/02_customers/6_Customers_ondelete.deluge) *(NEW workflow: `Customers -> Deleted -> Form Actions -> On Validate`)*
- [ ] [`6_Rental_Items_ondelete.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/04_rental_items/6_Rental_Items_ondelete.deluge) *(NEW workflow: `Rental_Items -> Deleted -> Form Actions -> On Validate`)*
- [ ] [`6_Devices_ondelete.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/05_devices/form_devices/6_Devices_ondelete.deluge) *(NEW workflow: `Devices -> Deleted -> Form Actions -> On Validate`)*
- [ ] [`6_Deployments_ondelete.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/form_deployments/6_Deployments_ondelete.deluge) *(NEW workflow: `Deployments -> Deleted -> Form Actions -> On Validate`)*

---

## 4. Report Custom Actions & Schedules
- [ ] **Report `All_Deployments`** -> Multi-Record Action **`Mark as Billed`** (`deployments_actions.open_mark_deployments_billed`): [`5_3_All_Deployments_customaction_open_mark_billed.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/07_deployments/report_all_deployments/5_3_All_Deployments_customaction_open_mark_billed.deluge)
- [ ] **NEW Report `All_Customers`** -> Multi-Record Action **`Sync from Zoho Books`** (`Namespace: customers_actions`, `Return: void`, `Arg: Customers selected_customers`): [`5_3_All_Customers_customaction_sync_books.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/02_customers/report_all_customers/5_3_All_Customers_customaction_sync_books.deluge)
- [ ] **NEW Report `All_Rental_Items`** -> Multi-Record Action **`Sync from Zoho Books`** (`Namespace: rental_items_actions`, `Return: void`, `Arg: Rental_Items selected_items`): [`5_1_All_Rental_Items_customaction_sync_books.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/04_rental_items/report_all_rental_items/5_1_All_Rental_Items_customaction_sync_books.deluge)
- [ ] **NEW Report `All_Rental_Items`** -> Report Header Action *(No Record Selection)* **`Sync New from Books`** (`Namespace: rental_items_actions`, `Return: void`, `Args: None`): [`5_2_All_Rental_Items_customaction_import_new.deluge`](file:///c:/Users/fazil_uxry2im/Documents/Beaver/Cureous%20Labs/scripts/04_rental_items/report_all_rental_items/5_2_All_Rental_Items_customaction_import_new.deluge)

---

## 5. Form Builder Field Deletions *(Run After Sections 2–4)*
*No pending field deletions.*
