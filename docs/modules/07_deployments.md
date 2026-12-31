# MODULE 07: DEPLOYMENTS (BEDSIDE PAIRING & FIELD DEPLOYMENT LEDGER)

**Form Name**: `Deployments`  
**Form Link Name**: `Deployments`  
**Default Report**: `All_Deployments`  
**Purpose**: Central operational ledger for pairing Control Units and Overlays at the patient bedside and tracking customer deployments across their lifecycle (Rental, Demo, Idle, Closed). Automatically synchronizes real-time device states and customer custody in the `Devices` module.

---

## 1. Core Operational Principles

- **Bedside Dynamic Pairing**: Control Units and Overlays are manufactured and inventoried independently. They are dynamically paired at the customer bedside during field deployment via this module.
- **Component Swap Flexibility**: A deployment supports deploying both a Control Unit and an Overlay, or a single component independently (e.g. replacing a faulty pump or soiled mattress without interrupting the patient's existing setup).
- **Automated Lifecycle Synchronization**: Whenever a deployment is created or updated, the system automatically synchronizes the physical asset status in the `Devices` master:
  - **Rental**: Device State becomes `"Rentally Active"`, `Current_Customer` is assigned, and `Current_Office` is cleared (`null`).
  - **Demo**: Device State becomes `"Active in Demo"`, `Current_Customer` is assigned, and `Current_Office` is cleared (`null`).
  - **Idle**: Device State becomes `"Idle with Customer"`, `Current_Customer` is assigned, and `Current_Office` is cleared (`null`).
  - **Closed**: Device State reverts to `"Available in Stock"`, `Current_Customer` is unassigned (`null`).
- **Conflict Prevention**: Validates that neither the selected Control Unit nor Overlay is currently actively deployed with another customer.

---

## 2. Field Specifications

| Field Label | Field Link Name | Type | Form UI Behavior / Constraints | Target Lookup | Referenced in Scripts | Cross-Module Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Customer** | `Customer` | Lookup | **User Entry on Add / Locked on Edit** (Mandatory, Relational Link to Customer Master) | `Customers` (`Customer_Name`) | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` | Sets `Devices.Current_Customer` on paired assets |
| **Control Unit** | `Control_Unit` | Lookup | **User Entry on Add / Locked on Edit** (Optional if Overlay provided; Add-Mode Deluge Lookup Filter & Validation: `Device_Type == "Control Unit" && Device_Stage == "6 - Ready Condition"` and `Device_State` in `["Available in Stock", "Idle with Customer"]` matching customer custody; swaps go through `Swap_Devices`) | `Devices` (`Serial_Number`) | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_1_Deployments_onuserinput_control_unit.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` | Direct asset allocation and readiness/state tracking |
| **Overlay** | `Overlay` | Lookup | **User Entry on Add / Locked on Edit** (Optional if Control Unit provided; Add-Mode Deluge Lookup Filter & Validation: `Device_Type == "Overlay" && Device_Stage == "6 - Ready Condition"` and `Device_State` in `["Available in Stock", "Idle with Customer"]` matching customer custody; swaps go through `Swap_Devices`) | `Devices` (`Serial_Number`) | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_2_Deployments_onuserinput_overlay.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` | Direct asset allocation and readiness/state tracking |
| **Deployment Start Date** | `Deployment_Start_Date` | Date | **User Entry** (Mandatory, Defaults to `zoho.currentdate`; physical device installation date; prior to first billing, changing it shifts `Fixed Monthly` `Next_Billing_From` & `Next_Billing_To` to match) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_11_Deployments_onuserinput_deployment_start_date.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` | Physical installation anchor |
| **Deployment End Date** | `Deployment_End_Date` | Date | **Hidden on Add** (Revealed, enabled, and mandatory when `Deployment_State == "Closed"`; must be `>= Deployment_Start_Date`; physical removal date) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` | Physical removal anchor (does not truncate billing end dates) |
| **Deployment State** | `Deployment_State` | Dropdown | **User Entry** (Mandatory; Add Mode choices: `"Rental"`, `"Demo"` defaulting to `"Rental"`; Edit Mode choices: `"Rental"`, `"Demo"`, `"Idle"`; closures flow through `Close_Deployments`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` | Triggers automated updates to `Devices.Device_State` |
| **Billing Mode** | `Billing_Mode` | Dropdown | **Dynamic User Entry** (Choices: `"Pay Per Use"`, `"Fixed Monthly"`; shown & mandatory when `Deployment_State == "Rental"`; locked after first billed cycle) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`<br>`scripts/07_deployments/form_deployments/2_4_Deployments_onuserinput_billing_mode.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` | Auto-resolves `Rental_Item` and determines cycle & rate tracking |
| **Rental Item** | `Rental_Item` | Lookup | **Hidden System Auto-Resolved** (Automatically populated from `Billing_Mode` + Device `Product_Model` via `resolve_rental_item` and `handle_bulk_deploy_devices` prior to first billing) | `Rental_Items` (`Item_Name`) | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`<br>`scripts/07_deployments/form_deployments/2_4_Deployments_onuserinput_billing_mode.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/functions/resolve_rental_item.deluge`<br>`scripts/functions/handle_bulk_deploy_devices.deluge`<br>`scripts/functions/handle_swap_devices.deluge`<br>`scripts/functions/handle_mark_deployments_billed.deluge` | Authoritative Zoho Books billing item (`Rental_Item_ID`) for Draft Invoices |
| **Rental Rate** | `Rental_Rate` | Currency | **Dynamic User Entry** (Shown & mandatory when `Fixed Monthly`; auto-filled from resolved `Rental_Item.Rate` when blank; hidden/cleared otherwise) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`<br>`scripts/07_deployments/form_deployments/2_4_Deployments_onuserinput_billing_mode.deluge`<br>`scripts/07_deployments/form_deployments/2_5_Deployments_onuserinput_rental_rate.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` | Base monthly rental rate before 5% GST |
| **GST Amount** | `GST_Amount` | Currency | **Disabled Auto-Calc** (5% of `Rental_Rate` rounded to 2 decimals; shown only for `"Fixed Monthly"`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_5_Deployments_onuserinput_rental_rate.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` | Statutory 5% GST derived from `Rental_Rate` |
| **Invoice Amount** | `Invoice_Amount` | Currency | **Disabled Auto-Calc** (`Rental_Rate + GST_Amount`; shown only for `"Fixed Monthly"`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_5_Deployments_onuserinput_rental_rate.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` | Monthly invoice total incl. GST |
| **Notes** | `Notes` | Multi Line | **Optional Operational / Billing Context** (Editable unless `"Closed"`, carried forward by `Swap_Devices`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/functions/handle_swap_devices.deluge`<br>`scripts/functions/handle_mark_deployments_billed.deluge` | Ward/Bed or PO remark copied into Books Draft Invoices & `Billing_Logs` |
| **Deployment Summary** | `Deployment_Summary` | Single Line | **Hidden on Add & Edit** (System-populated compact label: `<First 2 Words of Customer> \| <CU Serial> \| <OV Serial>`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/stateless_swap_devices/5_1_Swap_Devices_onclick_submit.deluge` | Human-readable Lookup Display Field for `Close_Deployments` and `Swap_Devices` |
| **Previous Deployment** | `Previous_Deployment` | Lookup | **Hidden on Add & Edit** (Bi-directional Related List parent link populated automatically when `Swap_Devices` replaces a deployment) | `Deployments` (`Deployment_Summary`) | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/functions/handle_swap_devices.deluge` | Links swap chains (`v1 -> v2 -> v3`) cleanly for Detail View Related Lists |
| **Return Report** | `Return_Report` | Single Line | **Hidden System Helper** (Passed via `?Return_Report=All_Devices` when launched from `All_Devices`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge`<br>`scripts/05_devices/report_all_devices/5_3_All_Devices_customaction_open_deploy_devices.deluge` | Redirects back to `All_Devices` (closing popup) on Submit |
| **Launch Alert** | `Launch_Alert` | Single Line | **Hidden System Helper** (Passed via `?Launch_Alert=<code>` from `open_deploy_devices`; cleared after alerting on load) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/05_devices/report_all_devices/5_3_All_Devices_customaction_open_deploy_devices.deluge` | Displays custom action validation alerts in `Deployments` On Load |
| **Bulk Deploy Mode?** | `Bulk_Mode` | Decision Box | **Shown on Add (standalone, Default `false`) / Hidden on Edit & Popups** (Checking switches via `openUrl` to `Bulk_Deploy_Devices` when `Return_Report` is empty) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_10_Deployments_onuserinput_bulk_mode.deluge` | 1-click transition from single `Deployments` entry to `Bulk_Deploy_Devices` |

---

## 3. Workflows & Deluge Scripts

### Workflow 1: On Form Load
- **File**: `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`
- **Trigger**: Created or Edited -> Form Actions -> On Load
- **Plain English Logic**:
  - In ADD Mode: Hide internal helper fields (`Return_Report`, `Launch_Alert`, `Deployment_Summary`, `Previous_Deployment`, `Billing_Day`, `Rental_Item`) and alert/clear any `Launch_Alert` code passed from `open_deploy_devices`. Set `Bulk_Mode = false` and show it when `Return_Report` is empty (hide in popup launches). Enable user input fields (`Customer`, `Control_Unit`, `Overlay`, `Deployment_Start_Date`, `Deployment_State`, `Billing_Mode`, `Notes`) and hide `Deployment_End_Date` / `Last_Billed_Period`. Default `Deployment_Start_Date` to `zoho.currentdate`. Clear `Deployment_State`, dynamically populate only `"Rental"` and `"Demo"`, and default to `"Rental"`. When `Customer` is pre-filled and `Billing_Mode` is blank for a Rental, auto-default `Billing_Mode` from `Customers.Customer_Type` (`"Business"` → `"Pay Per Use"`, `"Individual"` → `"Fixed Monthly"`). For both `"Fixed Monthly"` and `"Pay Per Use"`, show and enable `Rental_Rate` + `Discount` (default `0.00`), while showing disabled `GST_Amount` + `Invoice_Amount` strictly for `"Fixed Monthly"` (hiding them for `"Pay Per Use"`). When `Billing_Mode` is chosen for a Rental, show and enable `Next_Billing_From` and `Next_Billing_To` (`Pay Per Use`: defaults to `zoho.currentdate` → month-end; `Fixed Monthly`: defaults to `Deployment_Start_Date` → `+1 month - 1 day`) along with read-only `Next_Billing_Period`; hide them when `Billing_Mode` is blank or `Deployment_State != "Rental"`. Dynamically filter `Control_Unit` and `Overlay` lookups in a single combined query (`"6 - Ready Condition"` + `"Available in Stock"` or `"Idle with Customer"`), preserving URL pre-fills and auto-filling `Rental_Rate` from `Rental_Item.Rate` when `Rental_Item` is pre-set and `Rental_Rate` is blank (computing `GST_Amount` & `Invoice_Amount` from `max(0, Rental_Rate - Discount)` only for `"Fixed Monthly"`).
  - In EDIT Mode: Hide `Bulk_Mode` and `Rental_Item`. If the record is already marked `"Closed"`, reveal `Deployment_End_Date` and lock all fields (`Customer`, `Control_Unit`, `Overlay`, `Deployment_Start_Date`, `Deployment_End_Date`, `Deployment_State`, `Billing_Mode`, `Rental_Rate`, `Discount`, `Next_Billing_From`, `Next_Billing_To`, `Notes`), showing `Rental_Rate`/`Discount` for both Rental modes and `GST_Amount`/`Invoice_Amount` only for `"Fixed Monthly"`. Otherwise, lock `Customer`, `Control_Unit`, and `Overlay` (so swaps/closures flow through `Close_Deployments` / `Swap_Devices`), keep `Notes` editable, populate active choices (`"Rental"`, `"Demo"`, `"Idle"`), and for `"Rental"` show `Rental_Rate` & `Discount` (plus `GST_Amount`/`Invoice_Amount` only for `"Fixed Monthly"`), `Next_Billing_From`, `Next_Billing_To`, and `Next_Billing_Period` (editable until `Last_Billed_Period` is populated, then locked alongside `Billing_Mode`). For `"Idle"`, show locked `Next_Billing_From`/`Next_Billing_To`/`Next_Billing_Period` only if an unsettled billing period remains.

### Workflow 2.1: On User Input (Control Unit)
- **File**: `scripts/07_deployments/form_deployments/2_1_Deployments_onuserinput_control_unit.deluge` (calls `scripts/functions/resolve_rental_item.deluge` & `scripts/functions/compute_billing_period.deluge`)
- **Trigger**: Created or Edited -> Field Actions -> `Control_Unit` -> On User Input
- **Plain English Logic**:
  - Step 1: If a Control Unit is selected, query `Devices` using a pre-assigned ID variable to verify `Device_Type == "Control Unit"`. In Add mode, enforce `Device_Stage == "6 - Ready Condition"` and `Device_State` in `["Available in Stock", "Idle with Customer"]` (auto-filling `Customer` if blank or blocking custody mismatch); alert and clear if invalid.
  - Step 2: Prior to first billing (`Last_Billed_Period` empty) when `Deployment_State == "Rental"`, if `Customer` is set (including when auto-filled) and `Billing_Mode` is blank, auto-default `Billing_Mode`, rate/discount visibility, and `Next_Billing_From`/`To` from `Customers.Customer_Type`. Then resolve `Rental_Item` via `resolve_rental_item` (falling back to `Overlay` if `Control_Unit` is cleared), auto-fill `Rental_Rate` when blank or matching the previous item's default rate (preserving custom overrides), and compute 5% `GST_Amount` and `Invoice_Amount` for `"Fixed Monthly"`.

### Workflow 2.2: On User Input (Overlay)
- **File**: `scripts/07_deployments/form_deployments/2_2_Deployments_onuserinput_overlay.deluge` (calls `scripts/functions/resolve_rental_item.deluge` & `scripts/functions/compute_billing_period.deluge`)
- **Trigger**: Created or Edited -> Field Actions -> `Overlay` -> On User Input
- **Plain English Logic**:
  - Step 1: If an Overlay is selected, query `Devices` using a pre-assigned ID variable to verify `Device_Type == "Overlay"`. In Add mode, enforce `Device_Stage == "6 - Ready Condition"` and `Device_State` in `["Available in Stock", "Idle with Customer"]` (auto-filling `Customer` if blank or blocking custody mismatch); alert and clear if invalid.
  - Step 2: Prior to first billing (`Last_Billed_Period` empty) when `Deployment_State == "Rental"`, if `Customer` is set (including when auto-filled) and `Billing_Mode` is blank, auto-default `Billing_Mode`, rate/discount visibility, and `Next_Billing_From`/`To` from `Customers.Customer_Type`. Then resolve `Rental_Item` via `resolve_rental_item` (preferring `Control_Unit`'s `Product_Model` if already set), auto-fill `Rental_Rate` when blank or matching the previous item's default rate (preserving custom overrides), and compute 5% `GST_Amount` and `Invoice_Amount` for `"Fixed Monthly"`.

### Workflow 2.3: On User Input (Deployment State)
- **File**: `scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Deployment_State` -> On User Input
- **Plain English Logic**:
  - Step 1: If user selects `"Closed"`, show and enable `Deployment_End_Date`, and auto-populate it with `zoho.currentdate` if empty.
  - Step 2: If user switches back to `"Rental"`, show `Billing_Mode` (keeping `Rental_Item` hidden), show/enable `Rental_Rate` & `Discount` (default `0.00`) for both `"Fixed Monthly"` and `"Pay Per Use"` (showing `GST_Amount` & `Invoice_Amount` only for `"Fixed Monthly"`), and once `Billing_Mode` is selected, show/enable `Next_Billing_From` and `Next_Billing_To` (auto-defaulting prior to first billing); if `"Demo"` (or `"Idle"` with no started billing period), hide and clear billing fields including `Rental_Item` and `Discount`; if switching `"Rental"` -> `"Idle"` in Edit mode when `Next_Billing_From <= zoho.currentdate`, keep the pending settlement period locked/visible so Finance can still mark it billed.

### Workflow 2.4: On User Input (Billing Mode)
- **File**: `scripts/07_deployments/form_deployments/2_4_Deployments_onuserinput_billing_mode.deluge` (calls `scripts/functions/resolve_rental_item.deluge`)
- **Trigger**: Created or Edited -> Field Actions -> `Billing_Mode` -> On User Input
- **Plain English Logic**:
  - Step 1: Keeps `Rental_Item` hidden and automatically resolves `Rental_Item` via `resolve_rental_item` from `Billing_Mode`, `Control_Unit`/`Overlay` `Product_Model`, and `Customer_Type`, auto-filling `Rental_Rate` from `Rental_Item.Rate` for both `"Fixed Monthly"` and `"Pay Per Use"` (on Add or when blank). Shows & enables `Rental_Rate` + `Discount` (default `0.00`) for both modes; shows & computes `GST_Amount` and `Invoice_Amount` from `max(0, Rental_Rate - Discount)` strictly for `"Fixed Monthly"` (hiding & clearing both for `"Pay Per Use"`).
  - Step 2: Before first billing (`Last_Billed_Period` empty), show/enable `Next_Billing_From` and `Next_Billing_To`, defaulting `Next_Billing_From` to `zoho.currentdate` (`Pay Per Use` -> month-end) or `Deployment_Start_Date` (`Fixed Monthly` -> `+1 month - 1 day`), and computing `Next_Billing_To`, `Billing_Day`, and `Next_Billing_Period`.

### Workflow 2.5: On User Input (Rental Rate)
- **File**: `scripts/07_deployments/form_deployments/2_5_Deployments_onuserinput_rental_rate.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Rental_Rate` -> On User Input
- **Plain English Logic**:
  - Calculates 5% `GST_Amount` and total `Invoice_Amount` from `max(0, Rental_Rate - Discount)` strictly when `Billing_Mode == "Fixed Monthly"`; keeps both `null` for `"Pay Per Use"`.

### Workflow 2.9: On User Input (Discount)
- **File**: `scripts/07_deployments/form_deployments/2_9_Deployments_onuserinput_discount.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Discount` -> On User Input
- **Plain English Logic**:
  - Recalculates 5% `GST_Amount` and total `Invoice_Amount` from `max(0, Rental_Rate - Discount)` strictly when `Billing_Mode == "Fixed Monthly"` whenever `Discount` changes; keeps both `null` for `"Pay Per Use"`.

### Workflow 2.6: On User Input (Next Billing From)
- **File**: `scripts/07_deployments/form_deployments/2_6_Deployments_onuserinput_next_billing_from.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Next_Billing_From` -> On User Input
- **Plain English Logic**:
  - Prior to first billing, recomputes `Billing_Day`, `Next_Billing_To`, and `Next_Billing_Period` whenever the user edits `Next_Billing_From` (or clears them if blank).

### Workflow 2.7: On User Input (Next Billing To)
- **File**: `scripts/07_deployments/form_deployments/2_7_Deployments_onuserinput_next_billing_to.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Next_Billing_To` -> On User Input
- **Plain English Logic**:
  - Prior to first billing, validates `Next_Billing_To >= Next_Billing_From` and refreshes `Next_Billing_Period` when the user manually edits `Next_Billing_To`.

### Workflow 2.8: On User Input (Customer)
- **File**: `scripts/07_deployments/form_deployments/2_8_Deployments_onuserinput_customer.deluge`
- **Trigger**: Created -> Field Actions -> `Customer` -> On User Input
- **Plain English Logic**:
  - In Add mode, scopes `Control_Unit` and `Overlay` choices to Stock + the chosen Customer's Idle devices (clearing mismatched selections immediately), auto-defaults `Billing_Mode` from `Customers.Customer_Type`, resolves `Rental_Item` and `Rental_Rate` (updating when blank or matching the previous item's default rate), computes `GST_Amount` & `Invoice_Amount` for `"Fixed Monthly"`, and sets `Next_Billing_From` / `Next_Billing_To`.

### Workflow 2.11: On User Input (Deployment Start Date)
- **File**: `scripts/07_deployments/form_deployments/2_11_Deployments_onuserinput_deployment_start_date.deluge` (calls `scripts/functions/compute_billing_period.deluge`)
- **Trigger**: Created or Edited -> Field Actions -> `Deployment_Start_Date` -> On User Input
- **Plain English Logic**:
  - Prior to first billing (`Last_Billed_Period` empty), whenever `Deployment_State == "Rental"` and `Billing_Mode == "Fixed Monthly"`, shifts `Next_Billing_From` to the updated `Deployment_Start_Date` and recomputes `Billing_Day`, `Next_Billing_To`, and `Next_Billing_Period`.

### Workflow 3: On Form Validate
- **File**: `scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` (calls `scripts/functions/format_deployment_summary.deluge`)
- **Trigger**: Created or Edited -> Form Actions -> On Validate
- **Plain English Logic**:
  - Step 1: Mandatory checks: Assert `Customer`, `Deployment_Start_Date`, and `Deployment_State` are provided.
  - Step 2: System Pairing guard: Assert at least one physical component (`Control_Unit` or `Overlay`) is selected.
  - Step 3: Date validation: If `Deployment_End_Date` is provided, assert `Deployment_End_Date >= Deployment_Start_Date`.
  - Step 4: Closure validation: If `Deployment_State == "Closed"`, assert `Deployment_End_Date` is not empty.
  - Step 5: Rental Billing validation (prior to first billing): Enforce `Billing_Mode` for `"Rental"`; automatically resolve hidden `Rental_Item` via `resolve_rental_item` (from `Billing_Mode` + Device `Product_Model` + `Customer_Type`), auto-fill `Rental_Rate` from `Rental_Item.Rate` if blank for both modes, default `Discount` to `0.00`, and block negative `Discount`. For `"Fixed Monthly"`, require `Rental_Rate > 0`, assert `Discount <= Rental_Rate`, and compute 5% `GST_Amount` + `Invoice_Amount` from `Rental_Rate - Discount`. For `"Pay Per Use"`, allow optional `Rental_Rate >= 0`, assert `Discount <= Rental_Rate` when rate is set, and clear `GST_Amount`/`Invoice_Amount` to `null`. Enforce `Next_Billing_From` and `Next_Billing_To` (auto-defaulting only if `null` so manual user edits are preserved), assert `Next_Billing_To >= Next_Billing_From`, and set `Billing_Day` + `Next_Billing_Period`. Clears all billing fields (including `Rental_Item` and `Discount`) for `"Demo"`, and clears only unstarted/future billing fields (`Next_Billing_From > Today`) for `"Idle"` while preserving already-started/due periods for final settlement.
  - Step 6: Batched Hardware readiness check (Add Mode) & combined Double-Booking guard across `Devices` and `Deployments`.
  - Step 7: Summary Label generation: Delegates to `format_deployment_summary` (`<First 2 Words> | <CU Serial> | <OV Serial>`).

### Workflow 4: On Form Submission Success
- **File**: `scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` (delegates device sync to `scripts/functions/sync_deployment_devices.deluge`)
- **Trigger**: Created or Edited -> Form Actions -> On Success
- **Plain English Logic**:
  - Step 1: Invokes `thisapp.sync_deployment_devices(...)` inside `try-catch` error protection (`format_error_log`) to map `Deployment_State` to `Device_State`, `Current_Customer`, and `Current_Office` clearing on linked Control Unit and Overlay records.
  - Step 2: Logs any returned error string via `info` (`On Success` workflows do not support `alert`).
  - Step 3: If `Return_Report == "All_Devices"`, refreshes parent `All_Devices` and closes the popup modal; otherwise redirects to `#Report:All_Deployments`.

### Workflow 5: On Record Deletion Validate
- **File**: `scripts/07_deployments/form_deployments/6_Deployments_ondelete.deluge`
- **Trigger**: Deleted -> Form Actions -> On Validate
- **Plain English Logic**:
  - Step 1: Blocks deletion via `cancel delete` unless `Deployment_State == "Closed"` (directs users to `Close_Deployments`), or if referenced by `Billing_Logs` or `Previous_Deployment` swap chains.


---

## 4. Stateless Action Utilities & Report Custom Actions

To enable fast, interactive operational workflows on active deployments without opening or manually cloning individual records, dedicated stateless wizards (`Close_Deployments`, `Swap_Devices`, `Mark_Deployments_Billed`, and `Bulk_Deploy_Devices`) are implemented and launched as pre-filled pop-up modals from report toolbar/header actions (or opened directly standalone).

### Stateless Wizards & Action Buttons Map

| Action Button Label | Report & Placement | Condition | Launcher Function & Namespace | Target Stateless Form | Script Folder |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bulk Deploy** | `All_Deployments` -> Multiple Records *(+ `Deployments` Add `Bulk_Mode` toggle)* | Always | `open_bulk_deploy(Deployments selected_deployments)` *(Namespace: `deployments_actions`)* | `Bulk_Deploy_Devices` | `scripts/07_deployments/stateless_bulk_deploy/` |
| **Deploy Devices** *(Auto-Routes `3+` or `2+ CU/OV`)* | `All_Devices` -> Multiple Records | Always | `open_deploy_devices(Devices selected_devices)` *(Namespace: `Default`)* | `Bulk_Deploy_Devices` *(or single `Deployments` for `<= 2`)* | `scripts/07_deployments/stateless_bulk_deploy/` |
| **Bulk Deploy** | `All_Customers` -> Single Record | Always | `open_bulk_deploy_for_customer(Customers selected_customer)` *(Namespace: `customers_actions`)* | `Bulk_Deploy_Devices` | `scripts/07_deployments/stateless_bulk_deploy/` |
| **Close Deployments** | `All_Deployments` -> Multiple Records | Always | `open_close_deployments(Deployments selected_deployments)` *(Namespace: `deployments_actions`)* | `Close_Deployments` | `scripts/07_deployments/stateless_close_deployments/` |
| **Swap Devices** | `All_Deployments` -> Multiple Records | Always *(Single active row validated in script)* | `open_swap_devices(Deployments selected_deployments)` *(Namespace: `deployments_actions`)* | `Swap_Devices` | `scripts/07_deployments/stateless_swap_devices/` |
| **Mark as Billed** | `All_Deployments` -> Multiple Records *(+ `All_Customers` / `All_Billing_Logs`)* | Always | `open_mark_deployments_billed(Deployments selected_deployments)` *(Namespace: `deployments_actions`)* | `Mark_Deployments_Billed` | `scripts/07_deployments/stateless_mark_billed/` |

### Utility: Close Deployments (`Close_Deployments`)
- **Form Type**: Stateless Form (No record storage; executes Deluge on submit)
- **Form Link Name**: `Close_Deployments`
- **Fields**:
  1. **Deployments** `[Lookup -> Deployments, displaying Deployment_Summary - Multi-Select]`
     - Field Link Name: `Deployments`
     - Behavior: Mandatory; pre-filled from `All_Deployments` report custom actions (`?Deployments=...`) or manually selected standalone; Deluge Lookup Filter: `Deployment_State != "Closed"`.
  2. **End Date** `[Date]`
     - Field Link Name: `End_Date`
     - Behavior: Mandatory; defaults to `zoho.currentdate` on load; must be `>= Deployment_Start_Date` of all selected deployments; populates `Deployments.Deployment_End_Date`.
  3. **Collected?** `[Decision Box]`
     - Field Link Name: `Collected`
     - Behavior: Defaults to `false`. Controls whether `Return_Office` is shown and whether devices move to `"Available in Stock"` at `Return_Office` or remain `"Idle with Customer"`.
  4. **Return Office** `[Lookup -> Offices, displaying Office_Name]`
     - Field Link Name: `Return_Office`
     - Behavior: Hidden by default; dynamically displayed, auto-filled to `"Bangalore Office"`, and mandatory when `Collected == true`.
  5. **Device Condition** `[Dropdown]`
     - Field Link Name: `Device_Condition`
     - Behavior: Always visible, mandatory, defaults to `"Disinfection Needed"` on load; Choices: `"Disinfection Needed"`, `"Retesting Needed"`, `"Repair Needed"`, `"6 - Ready Condition"`.
  6. **Proceed to Billing?** `[Decision Box]`
     - Field Link Name: `Proceed_To_Billing`
     - Behavior: Defaults to `false`; hidden when pre-selected rows are exclusively `Demo` / unbillable. When checked on submit and closed rows still have pending billing periods, redirects straight into `Mark_Deployments_Billed` pre-selected with those closures.
  7. **Return Report** `[Single Line - Hidden System Helper]`
     - Field Link Name: `Return_Report`
     - Behavior: Hidden on load; receives `All_Deployments` when opened from a Report Custom Action popup so Submit refreshes the parent report and closes the modal (or hands off to `Mark_Deployments_Billed` in the parent tab when `Proceed_To_Billing == true`).
- **Workflows**:
  - **On Load**: `scripts/07_deployments/stateless_close_deployments/1_Close_Deployments_onload.deluge`
    - Hides `Return_Report`, relies on Native Lookup Filter (`Deployment_State != "Closed"`) for full `Deployments` search, validates any URL pre-filled IDs (silently excluding Closed rows), defaults `End_Date` to `zoho.currentdate`, defaults `Device_Condition` to `"Disinfection Needed"` (always shown/enabled), hides `Proceed_To_Billing` on non-Rental pre-fills, and hides `Return_Office` unless `Collected == true`.
  - **On User Input (Collected?)**: `scripts/07_deployments/stateless_close_deployments/2_1_Close_Deployments_onuserinput_collected.deluge`
    - Shows, enables, and auto-fills `Return_Office` to `"Bangalore Office"` (when blank) if `Collected == true`; hides and clears `Return_Office` when `Collected == false`.
  - **On Click of Submit**: `scripts/07_deployments/stateless_close_deployments/5_1_Close_Deployments_onclick_submit.deluge` (delegates to `scripts/functions/handle_close_deployments.deluge`)
    - Thin wrapper invokes `thisapp.handle_close_deployments(...)` inside `try-catch` error protection (`format_error_log`). Validates inputs (`Deployments`, `End_Date`, `Device_Condition`, and `Return_Office` when `Collected == true`), fetches selected deployments in 1 batch query, verifies `End_Date >= Deployment_Start_Date`, marks each active deployment `"Closed"` with `Deployment_End_Date`, preserves the full `Next_Billing_To` cycle end for both `Fixed Monthly` and `Pay Per Use` (clearing `Next_Billing_*` only if `End_Date < Next_Billing_From`), collects all linked `Control_Unit` and `Overlay` IDs, and fetches affected `Devices` in 1 batch query. Sets `Device_Stage = input.Device_Condition` on all affected devices; if `Collected == true`, sets `Device_State = "Available in Stock"`, `Current_Customer = null`, and `Current_Office = input.Return_Office`; if `Collected == false`, sets `Device_State = "Idle with Customer"`, `Current_Office = null`, and preserves `Current_Customer`. When `Proceed_To_Billing == true` and closed rows have pending cycles, opens `Mark_Deployments_Billed` pre-selected with the dominant `(Customer, Billing_Mode)` batch; otherwise refreshes parent report & closes modal (popup) or redirects to `All_Deployments` (standalone).

### Report Custom Action Integration on `All_Deployments`
- **Action 1 (Multiple Records)**: `Close Deployments` -> `scripts/07_deployments/report_all_deployments/5_1_All_Deployments_customaction_open_close_deployments.deluge` (`void open_close_deployments(Deployments selected_deployments)` — passes selected IDs & `Return_Report=All_Deployments` to `Close_Deployments`; Closed exclusions are alerted inside `On Load` with zero `alert` in the Report Custom Action)
- **Action 2 (Multiple Records)**: `Swap Devices` -> `scripts/07_deployments/report_all_deployments/5_2_All_Deployments_customaction_open_swap_devices.deluge` (`void open_swap_devices(Deployments selected_deployments)` — pre-fills `Swap_Devices` when 1 row is selected, or opens standalone picker; closed rows are alerted in `Swap_Devices` On Load)
- **Action 3 (Multiple Records)**: `Mark as Billed` -> `scripts/07_deployments/report_all_deployments/5_3_All_Deployments_customaction_open_mark_billed.deluge` (`void open_mark_deployments_billed(Deployments selected_deployments)` — filters selected rows to billable cycles (`Next_Billing_From != null && Deployment_State != "Demo"`), automatically isolates the dominant `(Customer, Billing_Mode)` batch when mixed rows are checked, and silently launches `Mark_Deployments_Billed` in full `"same window"` view with `Return_Report=All_Deployments`)
- **Action 4 (Multiple Records - Collection)**: `Bulk Deploy` -> `scripts/07_deployments/report_all_deployments/5_4_All_Deployments_customaction_open_bulk_deploy.deluge` (`void open_bulk_deploy(Deployments selected_deployments)` — launches `Bulk_Deploy_Devices` in full `"same window"` view with `Return_Report=All_Deployments`, automatically pre-filling `Customer` if selected rows share a single customer)

---

### Utility: Swap Devices (`Swap_Devices`)
- **Form Type**: Stateless Form (No record storage; executes Deluge on submit)
- **Form Link Name**: `Swap_Devices`
- **Fields**:
  1. **Deployment** `[Lookup -> Deployments, displaying Deployment_Summary - Single-Select]`
     - Field Link Name: `Deployment`
     - Behavior: Mandatory; pre-filled from `All_Deployments` report custom action (`?Deployment=...`) or manually selected standalone; Deluge Lookup Filter: `Deployment_State != "Closed"`.
  2. **Control Unit** `[Lookup -> Devices, displaying Serial_Number]`
     - Field Link Name: `Control_Unit`
     - Behavior: Disabled until `Deployment` is selected; auto-populated from `Deployment`; user-editable (can be swapped, added, or cleared if `Overlay` remains selected); Deluge Filter: `[current unit] + [Available in Stock] + [Idle with Customer at same Customer]`.
  3. **Overlay** `[Lookup -> Devices, displaying Serial_Number]`
     - Field Link Name: `Overlay`
     - Behavior: Disabled until `Deployment` is selected; auto-populated from `Deployment`; user-editable (can be swapped, added, or cleared if `Control_Unit` remains selected); Deluge Filter: `[current unit] + [Available in Stock] + [Idle with Customer at same Customer]`.
  4. **Date** `[Date]`
     - Field Link Name: `Swap_Date`
     - Behavior: Mandatory; defaults to `zoho.currentdate` on load; must be `>= Deployment_Start_Date` of the selected deployment.
  5. **Collected?** `[Decision Box]`
     - Field Link Name: `Collected`
     - Behavior: Hidden until an existing device is swapped out or removed; defaults to `false`. Controls visibility of `Return_Office` and whether swapped-out devices move to `"Available in Stock"` at `Return_Office` or remain `"Idle with Customer"`.
  6. **Return Office** `[Lookup -> Offices, displaying Office_Name]`
     - Field Link Name: `Return_Office`
     - Behavior: Hidden by default; dynamically displayed, auto-filled to `"Bangalore Office"`, and mandatory when a device is swapped out and `Collected == true`.
  7. **Device Condition** `[Dropdown]`
     - Field Link Name: `Device_Condition`
     - Behavior: Hidden until an existing device is swapped out or removed; mandatory when swapping out a device; defaults to `"Disinfection Needed"`; Choices: `"Disinfection Needed"`, `"Retesting Needed"`, `"Repair Needed"`, `"6 - Ready Condition"`.
  8. **Return Report** `[Single Line - Hidden System Helper]`
     - Field Link Name: `Return_Report`
     - Behavior: Hidden on load; receives `All_Deployments` when opened from a Report Custom Action popup so Submit refreshes the parent report and closes the modal.
- **Workflows**:
  - **On Load**: `scripts/07_deployments/stateless_swap_devices/1_Swap_Devices_onload.deluge` (calls `get_swap_device_choices`)
    - Hides `Return_Report`, relies on Native Lookup Filter (`Deployment_State != "Closed"`) for `Deployment`, defaults `Swap_Date` to `zoho.currentdate`, keeps `Collected`, `Return_Office`, and `Device_Condition` hidden until a swap-out occurs, disables `Control_Unit` and `Overlay` until a `Deployment` is selected, and when pre-filled via URL, loads ready CU/OV choices via `get_swap_device_choices`.
  - **On User Input (Deployment)**: `scripts/07_deployments/stateless_swap_devices/2_1_Swap_Devices_onuserinput_deployment.deluge` (calls `get_swap_device_choices`)
    - Resets return-tracking visibility (`Collected`, `Return_Office`, `Device_Condition` hidden), enables & filters `Control_Unit` and `Overlay` via `get_swap_device_choices`, and populates current devices, or clears/disables both when cleared.
  - **On User Input (Control_Unit)**: `scripts/07_deployments/stateless_swap_devices/2_2_Swap_Devices_onuserinput_control_unit.deluge`
    - Validates `Device_Type == "Control Unit"`. If differing from the source deployment's unit, enforces `"6 - Ready Condition"`, `"Available in Stock"`, and no active open deployment conflict (`ID != input.Deployment`), reverting invalid selections cleanly to the retained unit. Reveals `Collected?` and `Device_Condition` only when an existing unit is replaced or removed.
  - **On User Input (Overlay)**: `scripts/07_deployments/stateless_swap_devices/2_3_Swap_Devices_onuserinput_overlay.deluge`
    - Validates `Device_Type == "Overlay"`. If differing from the source deployment's unit, enforces `"6 - Ready Condition"`, `"Available in Stock"`, and no active open deployment conflict (`ID != input.Deployment`), reverting invalid selections cleanly to the retained unit. Reveals `Collected?` and `Device_Condition` only when an existing unit is replaced or removed.
  - **On User Input (Collected?)**: `scripts/07_deployments/stateless_swap_devices/2_4_Swap_Devices_onuserinput_collected.deluge`
    - Shows, enables, and auto-fills `Return_Office` to `"Bangalore Office"` (when blank) if `Collected == true`; hides and clears `Return_Office` when `Collected == false`.
  - **On Click of Submit**: `scripts/07_deployments/stateless_swap_devices/5_1_Swap_Devices_onclick_submit.deluge` (delegates to `scripts/functions/handle_swap_devices.deluge`)
    - Thin wrapper invokes `thisapp.handle_swap_devices(...)` inside `try-catch` error protection (`format_error_log`). Validates mandatory inputs (`Deployment`, at least one of `Control_Unit`/`Overlay`, `Swap_Date`), ensures a device change/addition/removal occurred, enforces `Device_Condition` (and `Return_Office` when `Collected == true`) only if an existing device is being swapped out, validates `Swap_Date >= Deployment_Start_Date`, and validates replacement readiness (`"6 - Ready Condition"` & `"Available in Stock"`) plus no open deployment conflict. Preserves full pending cycle on `Pay Per Use` (`Next_Billing_To` not truncated unless `Swap_Date < Next_Billing_From`) while scheduling the replacement row from `old_next_to + 1 day` (or `Swap_Date`), and carries `Fixed Monthly` billing (`Rental_Item`, `Rental_Rate`, `GST_Amount`, `Invoice_Amount`, `Notes`) forward seamlessly. Closes the old deployment (`Deployment_State = "Closed"`, `Deployment_End_Date = Swap_Date`), builds `Deployment_Summary`, inserts a new `Deployments` record inheriting `Customer`, `Deployment_State`, `Rental_Item`, and `Notes` with `Deployment_Start_Date = Swap_Date` and `Previous_Deployment = old_dep.ID`, and batch-updates `Devices`: swapped-out devices receive `Device_Stage = input.Device_Condition` (stamping `Mfg_Date` once if `"6 - Ready Condition"` and blank) and either `"Available in Stock"` / `Current_Customer = null` / `Current_Office = Return_Office` (when `Collected == true`) or `"Idle with Customer"` / `Current_Office = null` with `Current_Customer` preserved (when `Collected == false`), while new and retained devices are set to the active `Device_State`, `Current_Customer`, and `Current_Office = null`. Alerts only on validation/runtime error, and redirects silently to `All_Deployments` on success.

---

### Utility: Mark Deployments Billed (`Mark_Deployments_Billed`)
- **Form Type**: Stateless Form (No record storage; executes Deluge on submit)
- **Form Link Name**: `Mark_Deployments_Billed`
- **Fields**:
  1. **Customer** `[Lookup -> Customers, displaying Customer_Name]`
     - Field Link Name: `Customer`
     - Behavior: Mandatory selector; populated on load with customers who currently have at least one Rental or unsettled Idle/Closed deployment with an unbilled period (`Next_Billing_From != null && Deployment_State != "Demo"`), sorted alphabetically. Smart-defaults `Billing_Mode_Filter` when changed or pre-filled.
  2. **Billing Mode** `[Dropdown]`
     - Field Link Name: `Billing_Mode_Filter`
     - Behavior: Mandatory mode selector (`"Pay Per Use"`, `"Fixed Monthly"`); prevents mixing billing modes in one batch. Auto-defaults when `Customer` is chosen (matching single pending mode, or `Customers.Customer_Type` when both modes exist).
  3. **Show Due Only?** `[Decision Box]`
     - Field Link Name: `Show_Due_Only`
     - Behavior: Defaults to `true`. When checked, restricts choices to cycles where `Next_Billing_From <= zoho.currentdate` (auto-unchecked on load if URL pre-filled deployments are all future-dated).
  4. **Select All?** `[Decision Box]`
     - Field Link Name: `Select_All`
     - Behavior: Defaults to `false` (auto-set to `true` when opened via `Bill Customer` / `Bill Next Cycle` with `?Customer=<ID>`). Toggling checks or clears all currently visible `Deployments` for the selected `(Customer, Billing_Mode)` slice in one click.
  5. **Deployments** `[Lookup -> Deployments, Multi-Select]`
     - Field Link Name: `Deployments`
     - Behavior: Mandatory; disabled until BOTH `Customer` and `Billing_Mode_Filter` are selected; populated strictly for that single `(Customer, Billing_Mode)` slice. Multi-Field Display configured in Zoho Creator (`Deployment_Summary | Billing_Mode | Next_Billing_Period | Deployment_State | Invoice_Amount`).
  5. **Device Usages** `[Multi Line - Editable Aligned Grid]`
     - Field Link Name: `Device_Usages`
     - Behavior: Disabled until 1+ deployments are checked, then space-aligned via `format_aligned_grid`:
       - **Fixed Monthly (8 columns):** `Devices | From | To | Rental Rate | Discount | GST | Invoice Amount | Notes` — user edits `From`, `To`, `Rental Rate`, flat ₹ `Discount`, and optional `Notes` (pre-filled from `Deployments.Notes`), while 5% `GST` and `Invoice Amount` auto-calculate safely via Law 5 Rule 6 diff guard.
       - **Pay Per Use (3 columns):** `Devices | From | To` — cycle-advance table for `"Mark as Billed"` while Pay Per Use invoicing remains reserved.
  6. **Validation** `[Rich Text - Conditional Disabled Issue-Only Dashboard]`
     - Field Link Name: `Validation`
     - Behavior: Completely hidden when `0` errors exist. Revealed & disabled ONLY when validation issues exist, showing exact numbered row errors and fixes.
  7. **Invoice Preview** `[Rich Text - Conditional Disabled Read-Only Tax Invoice Mockup]`
     - Field Link Name: `Invoice_Preview`
     - Behavior: Hidden under `"Mark as Billed"` and `"Pay Per Use"`; revealed & disabled ONLY for `Fixed Monthly` when `"Dry Run"` or `"Create Draft Invoice"` is selected. Renders Cureous Labs' Tax Invoice layout (`Bill To`, CGST 2.5% + SGST 2.5% vs IGST 5%, grouped `(Rental_Item, Rate, Discount, From, To)` lines, Discount, Taxable Subtotal, and Grand Total).
  8. **Billing Action** `[Dropdown]`
     - Field Link Name: `Billing_Action`
     - Behavior: Always defaults to **`"Mark as Billed"`** (static choices: `"Mark as Billed"`, `"Dry Run"`, `"Create Draft Invoice"`, `"Waive / Clear Pending"`). Enabled whenever `1+` deployments selected; `"Dry Run"` / `"Create Draft Invoice"` guarded for `Fixed Monthly` only *(live Zoho Books `"Create Draft Invoice"` guarded until Phase 2)*; `"Waive / Clear Pending"` guarded for `Closed` / `Idle` deployments only (logs ₹0.00 audit row and clears `Next_Billing_*`).
  9. **Invoice Date** `[Date]`
     - Field Link Name: `Invoice_Date`
     - Behavior: Defaults to `zoho.currentdate`; hidden under `"Waive / Clear Pending"`, updates `Invoice_Preview` live under Dry Run / Draft and is saved as `Billing_Logs.Billed_Date`.
  10. **Manual Invoice Ref** `[Single Line - Optional]`
      - Field Link Name: `Manual_Invoice_Ref`
      - Behavior: Shown & enabled ONLY when `1+` deployments are selected and `Billing_Action == "Mark as Billed"`; writes optional manual invoice number into `Billing_Logs.Books_Invoice_Number`.
  11. **Return Report** `[Single Line - Hidden System Helper]`
      - Field Link Name: `Return_Report`
      - Behavior: Hidden on load; receives caller report link name (`All_Deployments`, `All_Customers`, or `All_Billing_Logs`) when opened in full `"same window"` view so Submit under `"Mark as Billed"` redirects cleanly back.
- **Workflows**:
  - **On Load**: `scripts/07_deployments/stateless_mark_billed/1_Mark_Deployments_Billed_onload.deluge` (calls `get_pending_billing_customers`, `get_pending_deployment_ids`, and `generate_mark_billed_usages`)
    - Hides `Return_Report`, `Validation`, and `Invoice_Preview`, defaults `Invoice_Date = zoho.currentdate`, `Show_Due_Only = true`, `Select_All = false`, and `Billing_Action = "Mark as Billed"`, populates pending `Customer` choices, resolves Customer & smart-defaulted `Billing_Mode_Filter` for URL pre-fills (auto-checking all eligible rows & setting `Select_All = true` when opened via `?Customer=<ID>` without explicit Deployment IDs), enables `Deployments` & `Select_All` only when ready, generates aligned `Device_Usages`, and shows `Validation` only on errors.
  - **On User Input (Customer)**: `scripts/07_deployments/stateless_mark_billed/2_1_Mark_Deployments_Billed_onuserinput_customer.deluge`
    - Smart-defaults `Billing_Mode_Filter` for the chosen Customer (matching single pending mode or `Customers.Customer_Type`), loads ONLY that `(Customer, Billing_Mode)` slice into `Deployments`, updates `Select_All`, resets `Device_Usages` & `Billing_Action`, and toggles `Validation`.
  - **On User Input (Billing Mode)**: `scripts/07_deployments/stateless_mark_billed/2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge`
    - Reloads `Deployments` strictly matching `(Customer, Billing_Mode_Filter)`, preserves `Select_All` selections across toggles, switches `Device_Usages` between 8-col Fixed Monthly and 3-col Pay Per Use formats, locks `Billing_Action` under Pay Per Use, and toggles `Validation` / `Invoice_Preview`.
  - **On User Input (Show Due Only?)**: `scripts/07_deployments/stateless_mark_billed/2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge`
    - Re-filters `(Customer, Billing_Mode)` choices between due cycles (`Next_Billing_From <= zoho.currentdate`) and all pending periods, keeps all new choices selected if `Select_All == true`, merges `Device_Usages`, gates `Billing_Action`, and toggles `Validation` / `Invoice_Preview`.
  - **On User Input (Deployments)**: `scripts/07_deployments/stateless_mark_billed/2_4_Mark_Deployments_Billed_onuserinput_deployments.deluge`
    - Syncs `Select_All` (`false` if unchecked below eligible count), generates/merges aligned `Device_Usages` rows, enables `Billing_Action` & `Manual_Invoice_Ref`, and toggles `Validation` / `Invoice_Preview`.
  - **On User Input (Select All?)**: `scripts/07_deployments/stateless_mark_billed/2_8_Mark_Deployments_Billed_onuserinput_select_all.deluge`
    - Selects or clears every eligible deployment in the active `(Customer, Billing_Mode, Show_Due_Only)` slice and refreshes `Device_Usages`, `Billing_Action`, `Manual_Invoice_Ref`, `Invoice_Preview`, and `Validation`.
  - **On User Input (Billing Action)**: `scripts/07_deployments/stateless_mark_billed/2_5_Mark_Deployments_Billed_onuserinput_billing_action.deluge`
    - Shows/renders `Invoice_Preview` only under Fixed Monthly + `"Dry Run"` / `"Create Draft Invoice"` (hiding under `"Mark as Billed"`), and toggles `Validation`.
  - **On User Input (Device Usages)**: `scripts/07_deployments/stateless_mark_billed/2_6_Mark_Deployments_Billed_onuserinput_device_usages.deluge`
    - Live-validates user edits in `Device_Usages`, auto-calculates 5% `GST` & `Invoice Amount` for Fixed Monthly, updates `Device_Usages` ONLY when normalized text differs (preventing re-trigger loading loops), updates `Invoice_Preview`, and shows/hides `Validation`.
  - **On User Input (Invoice Date)**: `scripts/07_deployments/stateless_mark_billed/2_7_Mark_Deployments_Billed_onuserinput_invoice_date.deluge`
    - Updates `Invoice_Preview` live under Fixed Monthly Dry Run / Draft and toggles `Validation`.
  - **On Click of Submit**: `scripts/07_deployments/stateless_mark_billed/5_1_Mark_Deployments_Billed_onclick_submit.deluge` (delegates to `scripts/functions/handle_mark_deployments_billed.deluge`)
    - Invokes `thisapp.handle_mark_deployments_billed(input.Deployments, input.Billing_Mode_Filter, input.Billing_Action, input.Device_Usages, input.Invoice_Date, input.Manual_Invoice_Ref)` inside `try-catch` (`format_error_log`). Under Fixed Monthly `"Dry Run"`, validates rules and alerts the summary with zero writes. Under `"Waive / Clear Pending"`, inserts a ₹0.00 `"Waived / Settled Zero"` audit row in `Billing_Logs` and clears `Next_Billing_*` on `Closed`/`Idle` deployments. Under `"Mark as Billed"`, writes `Billing_Logs` (capturing `Manual_Invoice_Ref`, `Discount`, `GST_Amount`, and `Invoice_Amount` for Fixed Monthly, and backfilling missing `Rental_Item`) and advances `Deployments.Next_Billing_*`, redirecting cleanly to `#Report:<Return_Report>` (or `#Report:All_Deployments`).

---

### Utility: Bulk Deploy Devices (`Bulk_Deploy_Devices`)
- **Form Type**: Stateless Form (No record storage; placed under `Wizards & Utilities`; executes batched Deluge on submit)
- **Form Link Name**: `Bulk_Deploy_Devices`
- **Fields**:
  1. **Customer** `[Lookup -> Customers, displaying Customer_Name]`
     - Field Link Name: `Customer`
     - Behavior: Mandatory; pre-fillable from `All_Customers` (`?Customer=...`) or auto-detected on load when selected `"Idle with Customer"` assets share 1 customer; triggers live custody check on change.
  2. **Deployment State** `[Dropdown]`
     - Field Link Name: `Deployment_State`
     - Behavior: Mandatory; choices `"Rental"` and `"Demo"`, defaulting to `"Rental"`. Drives `Deployment_Rows` columns (`Demo` 4-col vs `Rental` 8/10-col).
  3. **Billing Mode** `[Dropdown]`
     - Field Link Name: `Billing_Mode`
     - Behavior: Visible and mandatory when `Deployment_State == "Rental"`; choices `"Pay Per Use"`, `"Fixed Monthly"`; auto-defaulted from `Customers.Customer_Type` (`"Business"` → `"Pay Per Use"`, `"Individual"` → `"Fixed Monthly"`) on load or when `Customer` is selected while `Billing_Mode` is blank; switches `Deployment_Rows` between 8-column `Pay Per Use` and 10-column `Fixed Monthly` schemas while preserving pairings, dates, rates, discounts & notes.
  4. **Control Units / Overlays** `[Lookup -> Devices, displaying Serial_Number - Multi-Select]`
     - Field Link Names: `Select_Control_Units`, `Select_Overlays`
     - Behavior: Optional picker helpers filtered natively via Creator Lookup Filters (`Device_Type`, `Device_Stage == "6 - Ready Condition"`, `Device_State in ["Available in Stock", "Idle with Customer"]` — zero 200-cap `:ui.add`); URL pre-fills and `Customer` changes validate selected IDs cleanly against custody & open `Deployments`, and picker edits merge into `Deployment_Rows` via model-first pairing.
  5. **Deployment Rows (Editable Grid)** `[Multi Line]`
     - Field Link Name: `Deployment_Rows`
     - Behavior: Editable space-aligned pipe-separated grid via `format_aligned_grid` containing all per-row editable fields (no duplicate header date fields):
       - **Demo (4 cols):** `Control_Unit | Overlay | Start_Date | Notes`
       - **Rental + Pay Per Use (8 cols):** `Control_Unit | Overlay | Start_Date | Daily_Rate | Discount | Next_Billing_From | Next_Billing_To | Notes`
       - **Rental + Fixed Monthly (10 cols):** `Control_Unit | Overlay | Start_Date | Monthly_Rate | Discount | GST | Invoice_Amount | Next_Billing_From | Next_Billing_To | Notes`
       Supports model-first auto-pairing, inline date/rate/discount/note overrides, manual CU/OV swaps, and single-component rows; auto-calculates Fixed Monthly `GST` & `Invoice_Amount` using a normalized diff guard (`cur_cmp != tgt_cmp`) to prevent infinite AJAX reload loops.
  6. **Validation** `[Rich Text - Conditional Disabled Issue-Only Dashboard]`
     - Field Link Name: `Validation`
     - Behavior: Completely hidden when `0` errors exist (unless a launch notice is active). Revealed & disabled ONLY when errors occur, displaying exact numbered fixes (and reference rate chips only when a rate fails).
  7. **Return Report / Launch Alert** `[Single Line - Hidden System Helpers]`
     - Field Link Names: `Return_Report`, `Launch_Alert`
     - Behavior: Hidden on load; refreshes parent report & closes popup on submit and surfaces excluded/custody launch alerts cleanly.
- **Workflows**:
  - **On Load**: `scripts/07_deployments/stateless_bulk_deploy/1_Bulk_Deploy_Devices_onload.deluge` (calls `generate_bulk_deployment_rows`)
  - **On User Input (`Customer`)**: `scripts/07_deployments/stateless_bulk_deploy/2_1_Bulk_Deploy_Devices_onuserinput_customer.deluge`
  - **On User Input (`Deployment_State`)**: `scripts/07_deployments/stateless_bulk_deploy/2_2_Bulk_Deploy_Devices_onuserinput_deployment_state.deluge`
  - **On User Input (`Billing_Mode`)**: `scripts/07_deployments/stateless_bulk_deploy/2_3_Bulk_Deploy_Devices_onuserinput_billing_mode.deluge`
  - **On User Input (`Select_Control_Units` / `Select_Overlays`)**: `scripts/07_deployments/stateless_bulk_deploy/2_6_Bulk_Deploy_Devices_onuserinput_select_control_units.deluge`, `scripts/07_deployments/stateless_bulk_deploy/2_7_Bulk_Deploy_Devices_onuserinput_select_overlays.deluge`
  - **On User Input (`Deployment_Rows`)**: `scripts/07_deployments/stateless_bulk_deploy/2_8_Bulk_Deploy_Devices_onuserinput_deployment_rows.deluge`
  - **On Click of Submit**: `scripts/07_deployments/stateless_bulk_deploy/5_1_Bulk_Deploy_Devices_onclick_submit.deluge` (delegates to `scripts/functions/handle_bulk_deploy_devices.deluge` inside `try-catch`; reads per-row dates, rates & notes directly from `Deployment_Rows`, auto-computes `GST_Amount` & `Invoice_Amount`, batch-inserts `Deployments`, updates all `Devices` in 1 batch query, and redirects cleanly back to `#Report:<Return_Report>` or `#Report:All_Deployments`).
