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
| **Deployment Start Date** | `Deployment_Start_Date` | Date | **User Entry** (Mandatory, Defaults to `zoho.currentdate`; physical device installation date, independent of billing dates) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` | Physical installation anchor |
| **Deployment End Date** | `Deployment_End_Date` | Date | **Hidden on Add** (Revealed, enabled, and mandatory when `Deployment_State == "Closed"`; must be `>= Deployment_Start_Date`; physical removal date) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` | Physical removal anchor (does not truncate billing end dates) |
| **Deployment State** | `Deployment_State` | Dropdown | **User Entry** (Mandatory; Add Mode choices: `"Rental"`, `"Demo"` defaulting to `"Rental"`; Edit Mode choices: `"Rental"`, `"Demo"`, `"Idle"`; closures flow through `Close_Deployments`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` | Triggers automated updates to `Devices.Device_State` |
| **Deployment Summary** | `Deployment_Summary` | Single Line | **Hidden on Add & Edit** (System-populated compact label: `<First 2 Words of Customer> \| <CU Serial> \| <OV Serial>`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`<br>`scripts/07_deployments/stateless_swap_devices/5_1_Swap_Devices_onclick_submit.deluge` | Human-readable Lookup Display Field for `Close_Deployments` and `Swap_Devices` |
| **Return Report** | `Return_Report` | Single Line | **Hidden System Helper** (Passed via `?Return_Report=All_Devices` when launched from `All_Devices`) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge`<br>`scripts/05_devices/report_all_devices/5_3_All_Devices_customaction_open_deploy_devices.deluge` | Redirects back to `All_Devices` (closing popup) on Submit |
| **Launch Alert** | `Launch_Alert` | Single Line | **Hidden System Helper** (Passed via `?Launch_Alert=<code>` from `open_deploy_devices`; cleared after alerting on load) | — | `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/05_devices/report_all_devices/5_3_All_Devices_customaction_open_deploy_devices.deluge` | Displays custom action validation alerts in `Deployments` On Load |

---

## 3. Workflows & Deluge Scripts

### Workflow 1: On Form Load
- **File**: `scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`
- **Trigger**: Created or Edited -> Form Actions -> On Load
- **Plain English Logic**:
  - In ADD Mode: Hide internal helper fields (`Return_Report`, `Launch_Alert`, `Deployment_Summary`, `Billing_Day`) and alert/clear any `Launch_Alert` code passed from `open_deploy_devices`. Enable user input fields (`Customer`, `Control_Unit`, `Overlay`, `Deployment_Start_Date`, `Deployment_State`, `Billing_Mode`) and hide `Deployment_End_Date` / `Last_Billed_Period`. Default `Deployment_Start_Date` to `zoho.currentdate`. Clear `Deployment_State`, dynamically populate only `"Rental"` and `"Demo"`, and default to `"Rental"`. When `Billing_Mode` is chosen for a Rental, show and enable `Next_Billing_From` and `Next_Billing_To` (`Pay Per Use`: defaults to `zoho.currentdate` → month-end; `Fixed Monthly`: defaults to `Deployment_Start_Date` → `+1 month - 1 day`) along with read-only `Next_Billing_Period`; hide them when `Billing_Mode` is blank or `Deployment_State != "Rental"`. Dynamically filter `Control_Unit` and `Overlay` lookups to only include ready devices (`"6 - Ready Condition"` + `"Available in Stock"` or `"Idle with Customer"`), preserving URL pre-fills.
  - In EDIT Mode: If the record is already marked `"Closed"`, reveal `Deployment_End_Date` and lock all fields (`Customer`, `Control_Unit`, `Overlay`, `Deployment_Start_Date`, `Deployment_End_Date`, `Deployment_State`, `Billing_Mode`, `Rental_Rate`, `Next_Billing_From`, `Next_Billing_To`). Otherwise, lock `Customer`, `Control_Unit`, and `Overlay` (so swaps/closures flow through `Close_Deployments` / `Swap_Devices`), populate active choices (`"Rental"`, `"Demo"`, `"Idle"`), and for `"Rental"` show `Next_Billing_From`, `Next_Billing_To`, and `Next_Billing_Period` (editable until `Last_Billed_Period` is populated, then locked alongside `Billing_Mode`).

### Workflow 2.1: On User Input (Control Unit)
- **File**: `scripts/07_deployments/form_deployments/2_1_Deployments_onuserinput_control_unit.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Control_Unit` -> On User Input
- **Plain English Logic**:
  - Step 1: Check if a Control Unit is selected. If cleared, do nothing.
  - Step 2: Query the `Devices` record using pre-assigned ID variable to verify hardware type is `"Control Unit"`. If mismatched, alert user and clear field.
  - Step 3: In Add mode, verify `Device_Stage == "6 - Ready Condition"` and `Device_State` is `"Available in Stock"` or `"Idle with Customer"` (auto-filling `Customer` if blank or blocking custody mismatch if held by a different customer); if invalid, alert user and clear the selection.

### Workflow 2.2: On User Input (Overlay)
- **File**: `scripts/07_deployments/form_deployments/2_2_Deployments_onuserinput_overlay.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Overlay` -> On User Input
- **Plain English Logic**:
  - Step 1: Check if an Overlay is selected. If cleared, do nothing.
  - Step 2: Query the `Devices` record using pre-assigned ID variable to verify hardware type is `"Overlay"`. If mismatched, alert user and clear field.
  - Step 3: In Add mode, verify `Device_Stage == "6 - Ready Condition"` and `Device_State` is `"Available in Stock"` or `"Idle with Customer"` (auto-filling `Customer` if blank or blocking custody mismatch if held by a different customer); if invalid, alert user and clear the selection.

### Workflow 2.3: On User Input (Deployment State)
- **File**: `scripts/07_deployments/form_deployments/2_3_Deployments_onuserinput_deployment_state.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Deployment_State` -> On User Input
- **Plain English Logic**:
  - Step 1: If user selects `"Closed"`, show and enable `Deployment_End_Date`, and auto-populate it with `zoho.currentdate` if empty.
  - Step 2: If user switches back to `"Rental"`, show `Billing_Mode` and, once selected, show/enable `Next_Billing_From` and `Next_Billing_To` (auto-defaulting prior to first billing); if `"Demo"` or `"Idle"`, hide and clear all billing fields.

### Workflow 2.4: On User Input (Billing Mode)
- **File**: `scripts/07_deployments/form_deployments/2_4_Deployments_onuserinput_billing_mode.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Billing_Mode` -> On User Input
- **Plain English Logic**:
  - Step 1: Show and enable Fixed Monthly rate/GST/invoice fields when `"Fixed Monthly"` is chosen; hide and clear them otherwise.
  - Step 2: Before first billing (`Last_Billed_Period` empty), show/enable `Next_Billing_From` and `Next_Billing_To`, defaulting `Next_Billing_From` to `zoho.currentdate` (`Pay Per Use` -> month-end) or `Deployment_Start_Date` (`Fixed Monthly` -> `+1 month - 1 day`), and computing `Next_Billing_To`, `Billing_Day`, and `Next_Billing_Period`.

### Workflow 2.5: On User Input (Rental Rate)
- **File**: `scripts/07_deployments/form_deployments/2_5_Deployments_onuserinput_rental_rate.deluge`
- **Trigger**: Created or Edited -> Field Actions -> `Rental_Rate` -> On User Input
- **Plain English Logic**:
  - Calculates 5% `GST_Amount` and total `Invoice_Amount` whenever `Rental_Rate` changes.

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

### Workflow 3: On Form Validate
- **File**: `scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge`
- **Trigger**: Created or Edited -> Form Actions -> On Validate
- **Plain English Logic**:
  - Step 1: Mandatory checks: Assert `Customer`, `Deployment_Start_Date`, and `Deployment_State` are provided.
  - Step 2: System Pairing guard: Assert at least one physical component (`Control_Unit` or `Overlay`) is selected.
  - Step 3: Date validation: If `Deployment_End_Date` is provided, assert `Deployment_End_Date >= Deployment_Start_Date`.
  - Step 4: Closure validation: If `Deployment_State == "Closed"`, assert `Deployment_End_Date` is not empty.
  - Step 5: Rental Billing validation (prior to first billing): Enforce `Next_Billing_From` and `Next_Billing_To` (auto-defaulting only if `null` so manual user edits are preserved), assert `Next_Billing_To >= Next_Billing_From`, and set `Billing_Day` + `Next_Billing_Period`.
  - Step 6: Hardware readiness check (Add Mode) & Double-Booking guard: Assert ready condition / valid state / matching custody, and prevent overlapping active deployments.
  - Step 7: Summary Label generation: Format `Deployment_Summary` as `<First 2 Words> | <CU Serial> | <OV Serial>`.

### Workflow 4: On Form Submission Success
- **File**: `scripts/07_deployments/form_deployments/4_Deployments_onsuccess.deluge` (delegates device sync to `scripts/functions/sync_deployment_devices.deluge`)
- **Trigger**: Created or Edited -> Form Actions -> On Success
- **Plain English Logic**:
  - Step 1: Invokes `thisapp.sync_deployment_devices(...)` inside `try-catch` error protection (`format_error_log`) to map `Deployment_State` to `Device_State`, `Current_Customer`, and `Current_Office` clearing on linked Control Unit and Overlay records.
  - Step 2: Alerts only if an error string is returned.
  - Step 3: If `Return_Report == "All_Devices"`, redirect the parent window cleanly to `#Report:All_Devices` (closing the popup and refreshing `All_Devices`); otherwise redirect to `#Report:All_Deployments`.


---

## 4. Stateless Action Utilities & Report Custom Actions

To enable fast, interactive operational workflows on active deployments without opening or manually cloning individual records, dedicated stateless wizards (`Close_Deployments` and `Swap_Devices`) are implemented and launched as pre-filled pop-up modals from `All_Deployments` toolbar actions (or opened directly standalone).

### Stateless Wizards & Action Buttons Map

| Action Button Label | Report & Placement | Condition | Launcher Function & Namespace | Target Stateless Form | Script Folder |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Close Deployments** | `All_Deployments` -> Multiple Records | Always | `open_close_deployments(Deployments selected_deployments)` *(Namespace: `deployments_actions`)* | `Close_Deployments` | `scripts/07_deployments/stateless_close_deployments/` |
| **Swap Devices** | `All_Deployments` -> Multiple Records | Always *(Single active row validated in script)* | `open_swap_devices(Deployments selected_deployments)` *(Namespace: `deployments_actions`)* | `Swap_Devices` | `scripts/07_deployments/stateless_swap_devices/` |
| **Mark as Billed** | `All_Deployments` -> Multiple Records | Always | `open_mark_deployments_billed(Deployments selected_deployments)` *(Namespace: `deployments_actions`)* | `Mark_Deployments_Billed` | `scripts/07_deployments/stateless_mark_billed/` |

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
- **Workflows**:
  - **On Load**: `scripts/07_deployments/stateless_close_deployments/1_Close_Deployments_onload.deluge`
    - Dynamically filters `Deployments` via Deluge to active records (`Deployment_State != "Closed"`), preserves eligible URL pre-fills (alerting if any closed IDs were excluded), defaults `End_Date` to `zoho.currentdate`, defaults `Device_Condition` to `"Disinfection Needed"` (always shown/enabled), and hides `Return_Office` unless `Collected == true`.
  - **On User Input (Collected?)**: `scripts/07_deployments/stateless_close_deployments/2_1_Close_Deployments_onuserinput_collected.deluge`
    - Shows, enables, and auto-fills `Return_Office` to `"Bangalore Office"` (when blank) if `Collected == true`; hides and clears `Return_Office` when `Collected == false`.
  - **On Click of Submit**: `scripts/07_deployments/stateless_close_deployments/5_1_Close_Deployments_onclick_submit.deluge` (delegates to `scripts/functions/handle_close_deployments.deluge`)
    - Thin wrapper invokes `thisapp.handle_close_deployments(...)` inside `try-catch` error protection (`format_error_log`). Validates inputs (`Deployments`, `End_Date`, `Device_Condition`, and `Return_Office` when `Collected == true`), fetches selected deployments in 1 batch query, verifies `End_Date >= Deployment_Start_Date`, marks each active deployment `"Closed"` with `Deployment_End_Date`, preserves the full `Next_Billing_To` cycle end for both `Fixed Monthly` and `Pay Per Use` (clearing `Next_Billing_*` only if `End_Date < Next_Billing_From`), collects all linked `Control_Unit` and `Overlay` IDs, and fetches affected `Devices` in 1 batch query. Sets `Device_Stage = input.Device_Condition` on all affected devices; if `Collected == true`, sets `Device_State = "Available in Stock"`, `Current_Customer = null`, and `Current_Office = input.Return_Office`; if `Collected == false`, sets `Device_State = "Idle with Customer"`, `Current_Office = null`, and preserves `Current_Customer`. Alerts only on validation/runtime error, and redirects silently to `All_Deployments` on success.

### Report Custom Action Integration on `All_Deployments`
- **Action 1 (Multiple Records)**: `Close Deployments` -> `scripts/07_deployments/report_all_deployments/5_1_All_Deployments_customaction_open_close_deployments.deluge` (`void open_close_deployments(Deployments selected_deployments)` — filters selected rows to `Deployment_State != "Closed"`, blocks if zero active rows remain)
- **Action 2 (Multiple Records)**: `Swap Devices` -> `scripts/07_deployments/report_all_deployments/5_2_All_Deployments_customaction_open_swap_devices.deluge` (`void open_swap_devices(Deployments selected_deployments)` — pre-fills `Swap_Devices` when 1 row is selected, or opens standalone picker; closed rows are alerted in `Swap_Devices` On Load)
- **Action 3 (Multiple Records)**: `Mark as Billed` -> `scripts/07_deployments/report_all_deployments/5_3_All_Deployments_customaction_open_mark_billed.deluge` (`void open_mark_deployments_billed(Deployments selected_deployments)` — filters selected rows to `Next_Billing_From != null` and launches `Mark_Deployments_Billed`)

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
- **Workflows**:
  - **On Load**: `scripts/07_deployments/stateless_swap_devices/1_Swap_Devices_onload.deluge`
    - Dynamically filters `Deployment` to non-closed records, defaults `Swap_Date` to `zoho.currentdate`, keeps `Collected`, `Return_Office`, and `Device_Condition` hidden until a swap-out occurs, disables `Control_Unit` and `Overlay` until a `Deployment` is selected, and when pre-filled via URL, populates and filters `Control_Unit` and `Overlay` to `[current unit] + [Ready & Available in Stock]` (guarding against `"Closed"` records).
  - **On User Input (Deployment)**: `scripts/07_deployments/stateless_swap_devices/2_1_Swap_Devices_onuserinput_deployment.deluge`
    - Resets return-tracking visibility (`Collected`, `Return_Office`, `Device_Condition` hidden), enables & dynamically filters `Control_Unit` and `Overlay` (`[current unit] + [Ready & Available in Stock]`), and populates current devices, or clears/disables both when cleared.
  - **On User Input (Control_Unit)**: `scripts/07_deployments/stateless_swap_devices/2_2_Swap_Devices_onuserinput_control_unit.deluge`
    - Validates `Device_Type == "Control Unit"`. If differing from the source deployment's unit, enforces `"6 - Ready Condition"`, `"Available in Stock"`, and no active open deployment conflict (`ID != input.Deployment`), reverting invalid selections cleanly to the retained unit. Reveals `Collected?` and `Device_Condition` only when an existing unit is replaced or removed.
  - **On User Input (Overlay)**: `scripts/07_deployments/stateless_swap_devices/2_3_Swap_Devices_onuserinput_overlay.deluge`
    - Validates `Device_Type == "Overlay"`. If differing from the source deployment's unit, enforces `"6 - Ready Condition"`, `"Available in Stock"`, and no active open deployment conflict (`ID != input.Deployment`), reverting invalid selections cleanly to the retained unit. Reveals `Collected?` and `Device_Condition` only when an existing unit is replaced or removed.
  - **On User Input (Collected?)**: `scripts/07_deployments/stateless_swap_devices/2_4_Swap_Devices_onuserinput_collected.deluge`
    - Shows, enables, and auto-fills `Return_Office` to `"Bangalore Office"` (when blank) if `Collected == true`; hides and clears `Return_Office` when `Collected == false`.
  - **On Click of Submit**: `scripts/07_deployments/stateless_swap_devices/5_1_Swap_Devices_onclick_submit.deluge` (delegates to `scripts/functions/handle_swap_devices.deluge`)
    - Thin wrapper invokes `thisapp.handle_swap_devices(...)` inside `try-catch` error protection (`format_error_log`). Validates mandatory inputs (`Deployment`, at least one of `Control_Unit`/`Overlay`, `Swap_Date`), ensures a device change/addition/removal occurred, enforces `Device_Condition` (and `Return_Office` when `Collected == true`) only if an existing device is being swapped out, validates `Swap_Date >= Deployment_Start_Date`, and validates replacement readiness (`"6 - Ready Condition"` & `"Available in Stock"`) plus no open deployment conflict. Preserves full pending cycle on `Pay Per Use` (`Next_Billing_To` not truncated unless `Swap_Date < Next_Billing_From`) while scheduling the replacement row from `old_next_to + 1 day` (or `Swap_Date`), and carries `Fixed Monthly` billing forward seamlessly. Closes the old deployment (`Deployment_State = "Closed"`, `Deployment_End_Date = Swap_Date`), builds `Deployment_Summary`, inserts a new `Deployments` record inheriting `Customer` and `Deployment_State` with `Deployment_Start_Date = Swap_Date`, and batch-updates `Devices`: swapped-out devices receive `Device_Stage = input.Device_Condition` and either `"Available in Stock"` / `Current_Customer = null` / `Current_Office = Return_Office` (when `Collected == true`) or `"Idle with Customer"` / `Current_Office = null` with `Current_Customer` preserved (when `Collected == false`), while new and retained devices are set to the active `Device_State`, `Current_Customer`, and `Current_Office = null`. Alerts only on validation/runtime error, and redirects silently to `All_Deployments` on success.

---

### Utility: Mark Deployments Billed (`Mark_Deployments_Billed`)
- **Form Type**: Stateless Form (No record storage; executes Deluge on submit)
- **Form Link Name**: `Mark_Deployments_Billed`
- **Fields**:
  1. **Customer** `[Lookup -> Customers, displaying Customer_Name]`
     - Field Link Name: `Customer`
     - Behavior: Optional; filtered on load to customers who currently have at least one unbilled deployment (`Next_Billing_From != null`), sorted alphabetically. Automatically pre-filled on load if URL-selected rows all belong to a single customer.
  2. **Billing Mode Filter** `[Dropdown]`
     - Field Link Name: `Billing_Mode_Filter`
     - Behavior: Defaults to `"All"`; Choices: `"All"`, `"Pay Per Use"`, `"Fixed Monthly"`.
  3. **Show Due Only?** `[Decision Box]`
     - Field Link Name: `Show_Due_Only`
     - Behavior: Defaults to `false`. When checked, restricts choices and preview to cycles where `Next_Billing_From <= Today`.
  4. **Pending Deployments Preview** `[Add Notes]`
     - Field Link Name: `Pending_Preview`
     - Behavior: Hidden until a `Customer` is selected. Dynamically renders a modern, horizontal HTML table with column headers (`Sel`, `Devices`, `Billing Mode`, `State`, `Billing Period`, `Amount`, `Schedule`) showing matching unbilled deployments (including `"Closed"` deployments awaiting final settlement) and live selection badges.
  5. **Deployments** `[Lookup -> Deployments, displaying Deployment_Summary - Multi-Select]`
     - Field Link Name: `Deployments`
     - Behavior: Mandatory; dynamically populated via Deluge matching `Next_Billing_From != null` plus active `Customer`, `Billing_Mode_Filter`, and `Show_Due_Only` filters while preserving eligible selections.
  6. **Billing Action** `[Dropdown / Radio]`
     - Field Link Name: `Billing_Action`
     - Behavior: Mandatory; defaults to `"Invoice Created"`; Choices: `"Invoice Created"`, `"No Usage (Skip Pay Per Use Period)"`.
  7. **Books Invoice #** `[Single Line]`
     - Field Link Name: `Books_Invoice_Ref`
     - Behavior: Optional; shown & enabled only when `Billing_Action == "Invoice Created"`; appended cleanly to `Deployments.Last_Billed_Period` on submit.
- **Workflows**:
  - **On Load**: `scripts/07_deployments/stateless_mark_billed/1_Mark_Deployments_Billed_onload.deluge` (calls `get_pending_billing_customers`, `get_pending_deployment_ids`, and `render_pending_billing_table`)
    - Defaults `Billing_Mode_Filter = "All"`, `Show_Due_Only = false`, and `Billing_Action = "Invoice Created"`, populates `Customer` choices with pending customers (auto-filling `Customer` if URL pre-fill shares one customer), preserves pre-filled `Deployments`, shows modern HTML `Pending_Preview` table only when `Customer` is selected, and hides `Books_Invoice_Ref` if skipping usage.
  - **On User Input (Customer)**: `scripts/07_deployments/stateless_mark_billed/2_1_Mark_Deployments_Billed_onuserinput_customer.deluge`
    - Re-filters `Deployments` lookup and shows/renders the modern HTML `Pending_Preview` table when a `Customer` is selected (or hides/clears it when cleared).
  - **On User Input (Billing Mode Filter)**: `scripts/07_deployments/stateless_mark_billed/2_2_Mark_Deployments_Billed_onuserinput_billing_mode_filter.deluge`
    - Re-filters `Deployments` lookup and refreshes `Pending_Preview` by billing mode (when `Customer` is selected), resetting `"No Usage..."` to `"Invoice Created"` if `"Fixed Monthly"` is chosen.
  - **On User Input (Show Due Only?)**: `scripts/07_deployments/stateless_mark_billed/2_3_Mark_Deployments_Billed_onuserinput_show_due_only.deluge`
    - Re-filters `Deployments` lookup and refreshes `Pending_Preview` (when `Customer` is selected) between all unbilled cycles vs due/past cycles (`Next_Billing_From <= Today`).
  - **On User Input (Deployments)**: `scripts/07_deployments/stateless_mark_billed/2_4_Mark_Deployments_Billed_onuserinput_deployments.deluge`
    - Refreshes `Pending_Preview` row selection badges live (when `Customer` is selected) without resetting the `Deployments` lookup focus.
  - **On User Input (Billing Action)**: `scripts/07_deployments/stateless_mark_billed/2_5_Mark_Deployments_Billed_onuserinput_billing_action.deluge`
    - Shows/enables `Books_Invoice_Ref` for `"Invoice Created"` and hides/clears it for `"No Usage (Skip Pay Per Use Period)"`.
  - **On Click of Submit**: `scripts/07_deployments/stateless_mark_billed/5_1_Mark_Deployments_Billed_onclick_submit.deluge` (delegates to `scripts/functions/handle_mark_deployments_billed.deluge`)
    - Invokes `thisapp.handle_mark_deployments_billed(...)` inside `try-catch` (`format_error_log`). Records `Last_Billed_Period` (with optional `Books_Invoice_Ref` or `"No Usage (...)"`), clears `Next_Billing_*` on `"Closed"` rows, and advances `Next_Billing_From`, `Next_Billing_To`, and `Next_Billing_Period` via `advance_billing_period` on active rentals. Redirects silently to `All_Deployments` on success.
