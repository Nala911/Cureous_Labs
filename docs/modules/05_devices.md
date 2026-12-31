# MODULE 5: DEVICES (ASSET MASTER)

**Form Name**: `Devices`  
**Form Link Name**: `Devices`  
**Default Report**: `All_Devices`  
**Purpose**: Physical inventory tracking, manufacturing stage progress, and complete lifecycle ledger of EVERY individual piece of hardware.

---

## 1. Core Manufacturing & Operational Principles
- **Complete Independence**: Control Units (CU) and Overlays (OV) are manufactured, assembled, and stocked completely independently. They are **never** manufactured in fixed pairs.
- **Dynamic Bedside Pairing**: They are **never** manufactured in fixed pairs. They are paired dynamically at the patient bedside during field deployment.

### Serial Number Intelligence
- **Primary Key**: `Serial_Number` (Single Line, Mandatory, Unique, Barcode/QR enabled).
- **Format**: `[ModelPrefix][DeviceType][SequenceNumber]`
  - Device Type: `CU` -> "Control Unit", `OV` -> "Overlay"
  - Model Prefix: `ALT4` / `ALT` -> "Altern4™", `ETO` -> "Eturnal One™"
  - Examples: `ALT4CU053`, `ALTOV017`, `ETOCU065`, `ETOOV064`.

---

## 2. Field Specifications

### A. User Interactive Field (Entered on intake):
1. **Serial Number** `[Single Line]` (Mandatory, Unique, Primary Key, Barcode/QR capable)
   - Field Link Name: `Serial_Number`
   - Form Behavior: Visible & Enabled on Add; Locked in Edit mode.

### B. Auto-Derived Context & Model Fields:
3. **Device Type** `[Dropdown - Disabled Context]` (Auto-derived from serial: `"Control Unit"`, `"Overlay"`)
   - Field Link Name: `Device_Type`
   - Form Behavior: Visible & Disabled on Add and Edit.
4. **Product Model** `[Lookup -> Product_Models, displaying Product_Model_Name]` (Auto-derived hardware model lookup: `Altern4`, `Eturnal One`, etc.)
   - Field Link Name: `Product_Model`
   - Target Module: `Product_Models` (`Product_Model_Name`)
   - Form Behavior: Visible & Enabled on Add (auto-selected from `Product_Models` via serial prefix, user-editable); Visible & Locked in Edit mode.
5. **Lot** `[Lookup -> Lots, displaying Lot_ID]` (Manufacturing Lot Number)
   - Field Link Name: `Lot`
   - Target Module: `Lots` (`Lot_ID`)
   - Form Behavior: Visible & Enabled on Add (auto-populates with the latest lot record ID from `Lots`, user-editable); Visible & Enabled in Edit mode (technicians can reassign if needed).

### C. Metric & Lifecycle Fields (Hidden on Add):
*Note: These are operational status, customer/office assignment, and lifecycle metric fields. They are not entered during initial device intake and are hidden on Add mode.*
6. **Current Customer** `[Lookup -> Customers, displaying Customer_Name - Hidden on Add]` (Customer deployment allocation)
   - Field Link Name: `Current_Customer`
   - Form Behavior: Hidden on Add; Visible & Locked in Edit mode; shown in reports.
7. **Current Office** `[Lookup -> Offices, displaying Office_Name - Auto-Default on Add]` (Office / Warehouse location)
   - Field Link Name: `Current_Office`
   - Form Behavior: Visible & Enabled on Add (auto-defaults to `"Bangalore Office"` on load, user-editable); Visible & Locked in Edit mode; shown in reports. Updated via stock transfers / intake.
8. **Device Stage** `[Dropdown - Hidden on Add]` (Manufacturing, Logistics & Maintenance stage; editable in Edit mode except while actively deployed)
   - Field Link Name: `Device_Stage`
   - Form Behavior: Hidden on Add (auto-initialized to `"0 - Mfg Not Yet Started"`); Visible & Enabled in Edit mode (locked while `Device_State` is `"Rentally Active"` or `"Active in Demo"`) with shared lifecycle options plus hardware-specific Stages 1–2 dynamically filtered by `Device_Type`.
   - **Shared Lifecycle Options (Both Control Units & Overlays)**:
     - `0 - Mfg Not Yet Started`
     - `3 - Yet to Assemble`
     - `4 - Assembly in Progress`
     - `5 - Assembly Completed & Not Tested`
     - `6 - Ready Condition`
     - `Retesting Needed`
     - `Repair Needed`
     - `Disinfection Needed`
   - **Control Unit-Specific Options (Stages 1–2)**:
     - `1 - CU Enclosure Mfg in Progress`
     - `2 - CU Subsystems Assembled`
   - **Overlay-Specific Options (Stages 1–2)**:
     - `1 - OV in Screen Printing / Welding`
     - `2 - OV in Stitching`
9. **Device State** `[Dropdown - Hidden on Add]` (Commercial & deployment state)
   - Field Link Name: `Device_State`
   - Options: `"Rentally Active"`, `"Active in Demo"`, `"Idle with Customer"`, `"Available in Stock"`, `"Sold"`
   - Form Behavior: Hidden on Add (defaults to "Available in Stock" in background); Visible & Locked in Edit mode; updated during active customer deployment, returns, stock intake, or direct sale (`Warranty_CAMC` / `Sell_Devices`).
10. **Mfg Date** `[Date - Hidden on Add / Disabled on Edit]` (Immutable manufacturing completion date)
    - Field Link Name: `Mfg_Date`
    - Form Behavior: Hidden on Add; Visible & Disabled in Edit mode. Automatically stamped once with `zoho.currentdate` the first time the device reaches `"6 - Ready Condition"` (via `Devices` Form, `Update_Device_Stage`, `Bulk_Create_Devices`, `Close_Deployments`, or `Swap_Devices`) and remains unchanged through subsequent repairs, disinfection, or retesting.
11. **Sale Date / Warranty End Date / Coverage Valid Till / Coverage Status** `[Date, Date, Date, Formula - Hidden Unless Device_State == "Sold"]`
    - Field Link Names: `Sale_Date`, `Warranty_End_Date`, `Coverage_Valid_Till`, `Coverage_Status`
    - Form Behavior: `Sale_Date`, `Warranty_End_Date`, and `Coverage_Valid_Till` are hidden on Add and non-Sold records, and shown disabled on Edit when `Device_State == "Sold"` (auto-synced by `recompute_device_warranty`). `Coverage_Status` is a live Formula field evaluating `"Active (Standard Warranty)"`, `"Active (Extended CAMC)"`, or `"Expired"` when `"Sold"` (blank otherwise; untouched by script UI commands per Law 5 Rule 5).
12. **Bulk Create Mode?** `[Decision Box - Default false on Add / Hidden on Edit]`
    - Field Link Name: `Bulk_Mode`
    - Form Behavior: Shown only in Add mode (`default = false`). Checking `Bulk_Mode` immediately switches via `openUrl` (`2_3_Devices_onuserinput_bulk_mode.deluge`) to `Bulk_Create_Devices` so warehouse staff can jump straight to batch intake without sidebar navigation.

---

## 3. Workflows & Deluge Scripts

### Workflow 1: On Form Load
- **File**: `scripts/05_devices/form_devices/1_Devices_onload.deluge`
- **Trigger**: Created or Edited -> Form Actions -> On Load
- **Plain English Logic**:
  - In ADD Mode: Default `Bulk_Mode` Decision Box to `false` (`Single` mode) and show/enable it, enable `Serial_Number`, `Product_Model`, `Lot`, and `Current_Office` as interactive fields. Dynamically query `Lots` to auto-select the latest lot created by default and query `Offices` to auto-default `Current_Office` to `"Bangalore Office"`. Keep `Device_Type` disabled to provide clear context without user editing. Hide remaining lifecycle fields (`Current_Customer`, `Device_Stage`, `Device_State`, `Mfg_Date`).
  - In EDIT Mode: Hide `Bulk_Mode`, lock `Serial_Number` and `Product_Model`. Keep `Lot` enabled so technicians can reassign lots if necessary. Display and lock context and lifecycle fields (`Device_State`, `Device_Type`, `Current_Customer`, `Current_Office`, `Mfg_Date`). Dynamically filter `Device_Stage` by clearing static choices via `clear Device_Stage;` and loading hardware-specific stages from the shared standalone function `scripts/functions/get_device_stages.deluge` (`thisapp.get_device_stages(dev_type)`), re-asserting the current saved stage, and enabling `Device_Stage` unless `Device_State` is `"Rentally Active"` or `"Active in Demo"` (locked while actively deployed).

### Workflow 2.3: On User Input (Bulk Mode Toggle)
- **File**: `scripts/05_devices/form_devices/2_3_Devices_onuserinput_bulk_mode.deluge`
- **Trigger**: Created -> Field Actions -> `Bulk_Mode` -> On User Input
- **Plain English Logic**:
  - When `input.ID == null && input.Bulk_Mode == true`, redirects cleanly in the same window to `#Form:Bulk_Create_Devices`.

### Workflow 2: On User Input (Step 1: Serial Number)
- **File**: `scripts/05_devices/form_devices/2_1_Devices_onuserinput_serialnumber.deluge`
- **Trigger**: Created or Edited -> Field Actions -> Serial_Number -> On User Input
- **Plain English Logic**:
  - Step 1: If cleared, reset derived fields (`Device_Type`, `Product_Model`, `Device_Stage`, `Device_State`).
  - Step 2: Calls `scripts/functions/parse_device_serial.deluge` (`thisapp.parse_device_serial`) to sanitize `Serial_Number`, validate `CU`/`OV` and `ALT`/`ET` model prefix, and derive `Device_Type` and target `Product_Model` name.
  - Step 3: Duplicate check: Check if `Serial_Number` exists in `Devices`. If found, alert user and clear dependent fields.
  - Step 4: Auto-initialize `Device_Stage` to `"0 - Mfg Not Yet Started"` for both Control Units and Overlays.
  - Step 5: Queries `Product_Models` for the parsed model name to assign `Product_Model` lookup, while allowing user to edit/reassign (e.g. choose `"Eturnal One with foam"`).
  - Step 6: Initialize `Device_State = "Available in Stock"`.

### Workflow 2.2: On Update of Device Stage (Auto-Harmonization Guard)
- **File**: `scripts/05_devices/form_devices/2_2_Devices_onupdate_devicestage.deluge`
- **Trigger**: Edited -> Field Actions -> Device_Stage -> On Update
- **Plain English Logic**:
  - Step 1: Detect hardware classification (`Control Unit` vs `Overlay`).
  - Step 2: Check whether updated `Device_Stage` is a hardware-specific Stage 1 or Stage 2 option (`1 - CU...` / `2 - CU...` vs `1 - OV...` / `2 - OV...`). Shared stages (`0`, `3`, `4`, `5`, `6 - Ready Condition`, `Retesting Needed`, `Repair Needed`, `Disinfection Needed`) pass through without conversion.
  - Step 3: If an Overlay receives a Control Unit Stage 1 or 2 (e.g. during report Bulk Edit), automatically convert it to the counterpart Overlay Stage 1 or 2 (`1 - OV in Screen Printing / Welding`, `2 - OV in Stitching`).
  - Step 4: If a Control Unit receives an Overlay Stage 1 or 2, automatically convert it to the counterpart Control Unit Stage 1 or 2 (`1 - CU Enclosure Mfg in Progress`, `2 - CU Subsystems Assembled`).
  - Step 5: If `Device_Stage == "6 - Ready Condition"` and `Mfg_Date` is `null`, stamp `Mfg_Date = zoho.currentdate` (preserving any existing `Mfg_Date`).

### Workflow 3: On Form Validation & Safety Guard
- **File**: `scripts/05_devices/form_devices/3_Devices_onvalidate.deluge`
- **Trigger**: Created or Edited -> Form Actions -> On Validate
- **Plain English Logic**:
  - Step 1: Mandatory check: Ensure `Serial_Number` is entered.
  - Step 2: Sanitize `Serial_Number` (trim & uppercase).
  - Step 3: Duplicate check: Query `Devices` to prevent duplicate serial numbers.
  - Step 4: Verify syntax via shared `scripts/functions/parse_device_serial.deluge` (must contain "CU" or "OV", and begin with valid `ALT`/`ET` prefix).
  - Step 5: Safety fallback: Ensure `Device_Type`, `Product_Model` lookup (queries `Product_Models` for matching model ID if unassigned), `Lot` lookup (fallback to latest created lot from `Lots`), initial `Device_Stage` (`"0 - Mfg Not Yet Started"`), and `Device_State` (`"Available in Stock"`) are populated. Guard active Edit mode submissions so `"Rentally Active"` / `"Active in Demo"` devices remain at `"6 - Ready Condition"`.
  - Step 6: Bulk Edit & Compatibility Guard: Prevents assigning Overlay-specific Stages 1–2 to Control Units or Control Unit-specific Stages 1–2 to Overlays. Stamps `Mfg_Date = zoho.currentdate` once if `Device_Stage == "6 - Ready Condition"` and `Mfg_Date` is still `null`.

### Workflow 4: On Form Submission Success
- **File**: `scripts/05_devices/form_devices/4_Devices_onsuccess.deluge`
- **Trigger**: Created -> Form Actions -> On Success
- **Plain English Logic**:
  - Step 1: Redirect cleanly to `All_Devices` report view (`openUrl("#Report:All_Devices", "same window");`), returning user to master asset register.

### Workflow 5: On Record Deletion Validate
- **File**: `scripts/05_devices/form_devices/6_Devices_ondelete.deluge`
- **Trigger**: Deleted -> Form Actions -> On Validate
- **Plain English Logic**:
  - Step 1: Blocks deletion via `cancel delete` if `Device_State` is `"Rentally Active"`, `"Active in Demo"`, or `"Sold"`, or if any `Deployments` or `Warranty_CAMC` record references the device as `Control_Unit` or `Overlay`.

---

## 4. Stateless Bulk Action Utilities & Report Custom Actions

To provide high-speed, user-friendly batch processing without relying on Creator's slow native report bulk edit, two dedicated stateless utility forms are implemented and launched as pre-filled pop-up modals from `All_Devices`.

### Stateless Wizards & Action Buttons Map

| Action Button Label | Report & Placement | Condition | Launcher Function & Namespace | Target Stateless Form | Script Folder |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bulk Create Devices** | `Devices` Add Form (`Bulk_Mode`) & Sidebar (`Devices` section) | Add Mode | *`Bulk_Mode` Decision Box -> `openUrl("#Form:Bulk_Create_Devices", "same window")`* | `Bulk_Create_Devices` | `scripts/05_devices/stateless_bulk_create/` |
| **Update Stage** | `All_Devices` -> Multiple Records | Always | `open_update_stage(Devices selected_devices)` *(Namespace: `Default` / `devices_actions`)* | `Update_Device_Stage` | `scripts/05_devices/stateless_update_stage/` |
| **Update Custody** | `All_Devices` -> Multiple Records | Always | `open_update_custody(Devices selected_devices)` *(Namespace: `Default` / `devices_actions`)* | `Update_Device_Custody` | `scripts/05_devices/stateless_update_custody/` |
| **Deploy Devices** | `All_Devices` -> Multiple Records | Always | `open_deploy_devices(Devices selected_devices)` *(Namespace: `Default` / `devices_actions`)* | `Deployments` *(pre-filled popup)* | `scripts/05_devices/report_all_devices/` |
| **Sell Devices** | `All_Devices` -> Multiple Records | Always | `open_sell_devices(Devices selected_devices)` *(Namespace: `devices_actions`)* | `Sell_Devices` | `scripts/10_warranty_camc/stateless_sell_devices/` |
| **Extend CAMC** | `All_Devices` -> Multiple Records | Always | `open_extend_camc(Devices selected_devices)` *(Namespace: `devices_actions`)* | `Extend_CAMC` | `scripts/10_warranty_camc/stateless_extend_camc/` |

### A. Utility 1: Update Device Stage (`Update_Device_Stage`)
- **Form Type**: Stateless Form (No record storage; executes Deluge on submit)
- **Form Link Name**: `Update_Device_Stage`
- **Fields**:
  1. **Select Devices** `[Lookup -> Devices, displaying Serial_Number - Multi-Select]`
     - Field Link Name: `Select_Devices`
     - Behavior: Interactive field populated by user or pre-filled from `All_Devices` report custom action; filtered via Native Lookup Filter to exclude `"Rentally Active"`, `"Active in Demo"`, and `"Sold"` devices.
  2. **New Device Stage** `[Dropdown]`
     - Field Link Name: `New_Device_Stage`
     - Choices: Dynamically scoped via `scripts/functions/get_device_stages.deluge` (`"Control Unit"`, `"Overlay"`, or `"All"` for mixed/empty selections); no manual Form Builder choices required.
  3. **Return Report** `[Single Line - Hidden System Helper]`
     - Field Link Name: `Return_Report`
     - Behavior: Hidden on load; receives `All_Devices` when opened in a popup from Report Custom Action so Submit refreshes the parent report and closes the modal.
- **Automated Harmonization Principle**:
  - By default, if the batch contains mixed hardware types (Control Units and Overlays), shared stages (`0`, `3`, `4`, `5`, `6 - Ready Condition`, `Retesting Needed`, `Repair Needed`, `Disinfection Needed`) apply identically to all devices, while hardware-specific Stages 1–2 automatically map to the counterpart stage for the respective hardware (e.g. `1 - CU Enclosure Mfg in Progress` $\leftrightarrow$ `1 - OV in Screen Printing / Welding`).
- **Workflows**:
  - **On Load**: `scripts/05_devices/stateless_update_stage/1_Update_Device_Stage_onload.deluge`
    - Hides `Return_Report`, relies on the Native Lookup Filter for full `Select_Devices` search, validates any URL pre-filled `Select_Devices` IDs (excluding `"Rentally Active"` / `"Active in Demo"` devices), and scopes `New_Device_Stage` choices to Control Unit, Overlay, or All stages based on the selected hardware types.
  - **On User Input (Select Devices)**: `scripts/05_devices/stateless_update_stage/2_1_Update_Device_Stage_onuserinput_select_devices.deluge`
    - Dynamically re-scopes `New_Device_Stage` to Control Unit, Overlay, or All stages when users pick or change `Select_Devices` standalone, preserving any valid already-chosen stage.
  - **On Click of Submit**: `scripts/05_devices/stateless_update_stage/5_1_Update_Device_Stage_onclick_submit.deluge` (delegates to `scripts/functions/handle_update_device_stage.deluge`)
    - Thin wrapper invokes `thisapp.handle_update_device_stage(...)` inside `try-catch` error protection (`format_error_log`). Validates selection and stage, fetches target device records in 1 batch query, blocks execution if any selected device is `"Rentally Active"` or `"Active in Demo"`, iterates and updates `Device_Stage` with automatic hardware-stage mapping, alerts only on validation/runtime error, and refreshes parent report & closes modal (popup) or redirects to `All_Devices` (standalone).

### B. Utility 2: Update Device Custody (`Update_Device_Custody`)
- **Form Type**: Stateless Form (No record storage; executes Deluge on submit)
- **Form Link Name**: `Update_Device_Custody`
- **Fields**:
  1. **Select Devices** `[Lookup -> Devices, displaying Serial_Number - Multi-Select]`
     - Field Link Name: `Select_Devices`
     - Behavior: Interactive field populated by user or pre-filled from `All_Devices` report custom action; filtered via Native Lookup Filter to exclude `"Rentally Active"`, `"Active in Demo"`, and `"Sold"` devices.
  2. **Target Office** `[Lookup -> Offices, displaying Office_Name]`
     - Field Link Name: `Target_Office`
     - Behavior: Displayed side-by-side with `Target_Customer` on load; selecting an office auto-clears `Target_Customer`.
  3. **Target Customer** `[Lookup -> Customers, displaying Customer_Name]`
     - Field Link Name: `Target_Customer`
     - Behavior: Displayed side-by-side with `Target_Office` on load; selecting a customer auto-clears `Target_Office` and hides `Device_Condition`.
  4. **Device Condition** `[Dropdown]`
     - Field Link Name: `Device_Condition`
     - Behavior: Hidden by default; revealed, enabled, and defaulted to `"Disinfection Needed"` whenever `Target_Office` is chosen and `Select_Devices` includes at least one `"Idle with Customer"` unit returning to stock; Choices: `"Disinfection Needed"`, `"Retesting Needed"`, `"Repair Needed"`, `"6 - Ready Condition"`.
  5. **Return Report** `[Single Line - Hidden System Helper]`
     - Field Link Name: `Return_Report`
     - Behavior: Hidden on load; receives `All_Devices` when opened in a popup from Report Custom Action so Submit refreshes the parent report and closes the modal.
- **Workflows**:
  - **On Load**: `scripts/05_devices/stateless_update_custody/1_Update_Device_Custody_onload.deluge`
    - Hides `Return_Report` and `Device_Condition` initially, ensures both `Target_Office` and `Target_Customer` are visible and enabled side-by-side, relies on the Native Lookup Filter for full `Select_Devices` search, and validates only URL pre-filled `Select_Devices` IDs (excluding active deployments and `"Sold"` devices).
  - **On User Input (Target Office)**: `scripts/05_devices/stateless_update_custody/2_1_Update_Device_Custody_onuserinput_target_office.deluge`
    - Auto-clears `Target_Customer` whenever a `Target_Office` is selected, and reveals `Device_Condition` (defaulting to `"Disinfection Needed"`) if any selected device is `"Idle with Customer"`.
  - **On User Input (Target Customer)**: `scripts/05_devices/stateless_update_custody/2_2_Update_Device_Custody_onuserinput_target_customer.deluge`
    - Auto-clears `Target_Office` and hides/clears `Device_Condition` whenever a `Target_Customer` is selected.
  - **On User Input (Select Devices)**: `scripts/05_devices/stateless_update_custody/2_3_Update_Device_Custody_onuserinput_select_devices.deluge`
    - Reveals `Device_Condition` (defaulting to `"Disinfection Needed"`) when `Target_Office` is already selected and `Select_Devices` includes at least one `"Idle with Customer"` unit.
  - **On Click of Submit**: `scripts/05_devices/stateless_update_custody/5_1_Update_Device_Custody_onclick_submit.deluge` (delegates to `scripts/functions/handle_update_device_custody.deluge`)
    - Thin wrapper invokes `thisapp.handle_update_device_custody(...)` inside `try-catch` error protection (`format_error_log`). Validates selections, fetches target devices and checks `"Sold"` / active states (`"Rentally Active"` / `"Active in Demo"`) plus open `Deployments` (`Deployment_State != "Closed"`). Enforces `"6 - Ready Condition"` when `Target_Customer` is selected, and requires `Device_Condition` when returning `"Idle with Customer"` units to `Target_Office`. For `Target_Office`: updates `Current_Office`, clears `Current_Customer`, sets `Device_State = "Available in Stock"`, and updates `Device_Stage = Device_Condition` (plus `Mfg_Date` if `"6 - Ready Condition"` and blank) specifically on `"Idle with Customer"` units. For `Target_Customer`: updates `Current_Customer`, clears `Current_Office`, and sets `Device_State = "Idle with Customer"`. Alerts only on validation/runtime error, and refreshes parent report & closes modal (popup) or redirects to `All_Devices` (standalone).

### C. Utility 3: Bulk Create Devices (`Bulk_Create_Devices`)
- **Form Type**: Stateless Form (No record storage; launched via `Devices` Add `Bulk_Mode` toggle or Sidebar; executes Deluge on submit)
- **Form Link Name**: `Bulk_Create_Devices`
- **Fields**:
  1. **Serial Numbers** `[Multi Line]`
     - Field Link Name: `Serial_Numbers`
     - Behavior: Mandatory user entry supporting Excel/Google Sheets pasted columns, spaces, commas, tabs, and semicolons.
  2. **Device Rows (Editable Table)** `[Multi Line]`
     - Field Link Name: `Device_Rows`
     - Behavior: Editable space-aligned pipe-separated tabular text (`Serial_Number | Product_Model | Lot | Device_Stage | Current_Office`) auto-populated and padded via `format_aligned_grid` on `Serial_Numbers` input via `scripts/functions/generate_bulk_device_rows.deluge` (defaulting `Lot` to latest Lot, `Device_Stage` to `"0 - Mfg Not Yet Started"`, and `Current_Office` to `"Bangalore Office"`). Live-validated on edit without overwriting `Device_Rows` (preventing Creator re-trigger loops).
  3. **Validation** `[Rich Text]`
     - Field Link Name: `Validation`
     - Behavior: Disabled read-only issue-only HTML dashboard hidden completely when `0` errors remain (unless a paste-duplicate notice is active). When issues exist, renders only numbered row fixes and inline valid choices exclusively for the failing column(s) via `scripts/functions/validate_bulk_device_rows.deluge`.
  4. **Return Report** `[Single Line - Hidden System Helper]`
     - Field Link Name: `Return_Report`
     - Behavior: Hidden on load; optionally receives parent report link name when launched as a popup so Submit refreshes parent & closes cleanly.
- **Workflows**:
  - **On Load**: `scripts/05_devices/stateless_bulk_create/1_Bulk_Create_Devices_onload.deluge`
    - Hides `Return_Report` and `Validation`, disables `Validation`, and initializes the `Device_Rows` header template via `generate_bulk_device_rows("")`.
  - **On User Input (Serial Numbers)**: `scripts/05_devices/stateless_bulk_create/2_1_Bulk_Create_Devices_onuserinput_serial_numbers.deluge`
    - Calls `scripts/functions/generate_bulk_device_rows.deluge` to parse tokens, classify hardware & product model via `parse_device_serial`, populate aligned `Device_Rows` (with latest `Lot` and `"Bangalore Office"`), and show `Validation` only if errors or paste-duplicate notices occur.
  - **On User Input (Device Rows)**: `scripts/05_devices/stateless_bulk_create/2_2_Bulk_Create_Devices_onuserinput_device_rows.deluge`
    - Calls `scripts/functions/validate_bulk_device_rows.deluge` to re-validate and re-align edited `Device_Rows` in real time, immediately hiding `Validation` once 0 errors remain.
  - **On Click of Submit**: `scripts/05_devices/stateless_bulk_create/5_1_Bulk_Create_Devices_onclick_submit.deluge` (delegates to `scripts/functions/handle_bulk_create_devices.deluge`)
    - Thin wrapper invokes `thisapp.handle_bulk_create_devices(input.Device_Rows, input.Serial_Numbers)` inside `try-catch`. Reuses `validate_bulk_device_rows` for strict per-row validation (with automatic `Serial_Numbers` fallback if submitted before blur), alerts exact row/field fixes needed on any error, inserts all `Devices` records with `Device_State = "Available in Stock"` once 100% pass, and redirects cleanly to `#Report:<Return_Report>` (or `#Report:All_Devices` if unset).

### D. Report Custom Action Integration on `All_Devices`
- **Action 1**: `Update Stage` -> Collects selected device IDs and opens `Update_Device_Stage` in a pop-up window (`Select_Devices` and `Return_Report=All_Devices`); exclusions are alerted inside `On Load` (zero `alert` statements in Report Custom Actions).
  - **Function File**: `scripts/05_devices/report_all_devices/5_1_All_Devices_customaction_open_update_stage.deluge`
  - **Function Signature**: `void open_update_stage(Devices selected_devices)`
- **Action 2**: `Update Custody` -> Collects selected device IDs and opens `Update_Device_Custody` in a pop-up window (`Select_Devices` and `Return_Report=All_Devices`); exclusions are alerted inside `On Load`.
  - **Function File**: `scripts/05_devices/report_all_devices/5_2_All_Devices_customaction_open_update_custody.deluge`
  - **Function Signature**: `void open_update_custody(Devices selected_devices)`
- **Action 3**: `Deploy Devices` -> Smart router: excludes `"Rentally Active"`, `"Active in Demo"`, `"Sold"`, and non-ready assets; for 1 or 2 ready devices (at most 1 Control Unit and 1 Overlay), opens `Deployments` in a pre-filled popup window (`Control_Unit`, `Overlay`, `Customer`, and `Return_Report=All_Devices`); for `3+` selected devices (or `2+` Control Units / `2+` Overlays), opens `Bulk_Deploy_Devices` in full `"same window"` view with ready `Select_Control_Units`, `Select_Overlays`, detected `Customer`, `Return_Report=All_Devices`, and any exclusion alerts (`Launch_Alert`).
  - **Function File**: `scripts/05_devices/report_all_devices/5_3_All_Devices_customaction_open_deploy_devices.deluge`
  - **Function Signature**: `void open_deploy_devices(Devices selected_devices)`
- **Action 4**: `Sell Devices` -> Collects ready Stock/Idle Control Units & Overlays (excluding deployed or sold assets), auto-detects single Idle Customer, and opens `Sell_Devices` in full `"same window"` canvas with `Return_Report=All_Devices`.
  - **Function File**: `scripts/05_devices/report_all_devices/5_4_All_Devices_customaction_open_sell_devices.deluge`
  - **Function Signature**: `void open_sell_devices(Devices selected_devices)` *(Namespace: `devices_actions`)*
- **Action 5**: `Extend CAMC` -> Collects `"Sold"` Control Units & Overlays from selected devices, auto-detects owner Customer, and opens `Extend_CAMC` in full `"same window"` canvas with `Return_Report=All_Devices`.
  - **Function File**: `scripts/05_devices/report_all_devices/5_5_All_Devices_customaction_open_extend_camc.deluge`
  - **Function Signature**: `void open_extend_camc(Devices selected_devices)` *(Namespace: `devices_actions`)*
