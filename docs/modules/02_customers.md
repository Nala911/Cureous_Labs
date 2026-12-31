# MODULE 2: CUSTOMERS

**Form Name**: `Customers`  
**Form Link Name**: `Customers`  
**Default Report**: `All_Customers`  
**Purpose**: Stores institutional clients (hospitals, nursing homes) and homecare individuals. Links seamlessly to Zoho Books customer contacts.

---

## 1. Design Principle: Zero-Typing Customer Intake
The user enters **ONLY ONE FIELD**: `Customer Name` selected from a dynamic Zoho Books customer dropdown!  
No manual typing of IDs, customer types, or addresses. All customer asset summaries and device counts roll up dynamically via Zoho Creator Pages, Grouped Reports, and Detail View Related Lists (ensuring 100% live reporting without static counter columns).

---

## 2. Field Specifications

### A. User Interactive Field (The ONLY field user enters):
1. **Customer Name** `[Dropdown]` (Mandatory, dynamically populated with active Zoho Books customers)
   - Field Link Name: `Customer_Name`
   - Form Behavior: Visible & Enabled on Add; Locked in Edit mode.

### B. Auto-Derived Context & System Fields:
2. **Customer ID** `[Number - Hidden on Form]` (Primary Key / Zoho Books Contact ID, Mandatory, Unique)
   - Field Link Name: `Customer_ID`
   - Form Behavior: Hidden on Add and Edit (used purely for background Zoho Books API invoicing and uniqueness checks).
3. **Customer Type** `[Dropdown - Disabled Context]` (Auto-derived: `"Business"` or `"Individual"`)
   - Field Link Name: `Customer_Type`
   - Options: `"Business"`, `"Individual"`
   - Form Behavior: Visible & Disabled on Add and Edit.
4. **Billing Address** `[Multi-Line - Disabled Context]` (Auto-populated from Books billing address)
   - Field Link Name: `Billing_Address`
   - Form Behavior: Visible & Disabled on Add and Edit.
5. **Place of Supply** `[Single Line - Disabled Context]` (Auto-populated GST state code from Zoho Books, e.g. `"KA"`, `"TN"`, `"MH"`)
   - Field Link Name: `Place_of_Supply`
   - Form Behavior: Visible & Disabled on Add and Edit (used by `Mark_Deployments_Billed` to determine Intra-State CGST+SGST vs Inter-State IGST).

---

## 3. Workflows & Deluge Scripts

### Workflow 1: On Form Load
- **File**: `scripts/02_customers/1_Customers_onload.deluge` (calls `scripts/functions/get_unonboarded_books_customers.deluge` and `scripts/functions/get_books_org_id.deluge`)
- **Trigger**: Created or Edited -> Form Actions -> On Load
- **Plain English Logic**:
  - Step 1: Hide `Customer_ID` on form (internal Books Contact ID, zero UI clutter); disable context fields (`Customer_Type`, `Billing_Address`, `Place_of_Supply`) so user sees fetched details without editing.
  - Step 2: In Add mode (`input.ID == null`), enable `Customer_Name` for user selection, and show context fields (`Customer_Type`, `Billing_Address`, `Place_of_Supply`).
  - Step 3: In Add mode, calls `get_unonboarded_books_customers` (which reads or caches `BOOKS_ORG_ID` in `App_Settings`, paginates active Books contacts across pages up to 200 per page, excludes already onboarded customers, and sorts alphabetically inside `try-catch`) to populate `Customer_Name` (alerting only if a Books API error occurs).
  - Step 4: In Edit mode (`input.ID != null`), lock `Customer_Name`.

### Workflow 2: On User Input (Step 1: Customer Name)
- **File**: `scripts/02_customers/2_1_Customers_onuserinput_customername.deluge` (calls `scripts/functions/fetch_books_customer_profile.deluge` and `scripts/functions/format_books_billing_address.deluge`)
- **Trigger**: Created or Edited -> Field Actions -> Customer_Name -> On User Input
- **Plain English Logic**:
  - Step 1: If cleared, reset auto-derived fields and exit.
  - Step 2: Duplicate check: Check if `Customer_Name` already exists in `Customers`. If found, alert user and clear selection.
  - Step 3: Calls `fetch_books_customer_profile` (`try-catch` protected using cached `BOOKS_ORG_ID` from `App_Settings`) to search Books by exact `contact_name`, retrieve full profile via `getRecordsByID`, format address + GSTIN + Phone/Email via `format_books_billing_address`, extract `place_of_supply` (with `state_code`/`state`/GSTIN `29` fallback), and populate `Customer_ID`, `Customer_Type`, `Billing_Address`, and `Place_of_Supply`.

### Workflow 3: On Form Validation & Safety Guard
- **File**: `scripts/02_customers/3_Customers_onvalidate.deluge`
- **Trigger**: Created or Edited -> Form Actions -> On Validate
- **Plain English Logic**:
  - Step 1: Mandatory check: Ensure `Customer_Name` is selected and `Customer_ID` was retrieved.
  - Step 2: Duplicate check: Query `Customers` for existing `Customer_ID` or `Customer_Name` on other records (`ID != input.ID`). Alert and cancel submit if duplicate.

### Workflow 4: On Form Submission Success
- **File**: `scripts/02_customers/4_Customers_onsuccess.deluge`
- **Trigger**: Created -> Form Actions -> On Success
- **Plain English Logic**:
  - Step 1: Redirect cleanly to `All_Customers` report.

### Workflow 5: On Record Deletion Validate
- **File**: `scripts/02_customers/6_Customers_ondelete.deluge`
- **Trigger**: Deleted -> Form Actions -> On Validate
- **Plain English Logic**:
  - **Blocks deletion** via `cancel delete` if any `Devices` (`Current_Customer`), `Deployments`, `Billing_Logs`, or `Warranty_CAMC` reference the customer.

---

## 4. Report Custom Actions (`All_Customers`)

| Action Button Label | Report & Placement | Condition | Launcher Function & Namespace | Target Stateless Form | Script Folder |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bulk Deploy** | `All_Customers` -> Single Record | Always | `open_bulk_deploy_for_customer(Customers selected_customer)` *(Namespace: `customers_actions`)* | `Bulk_Deploy_Devices` | `scripts/07_deployments/stateless_bulk_deploy/` |
| **Sell Devices** | `All_Customers` -> Single Record | Always | `open_sell_devices_for_customer(Customers selected_customer)` *(Namespace: `customers_actions`)* | `Sell_Devices` | `scripts/10_warranty_camc/stateless_sell_devices/` |
| **Bill Customer** | `All_Customers` -> Single Record | Always | `open_customer_billing(Customers selected_customer)` *(Namespace: `customers_actions`)* | `Mark_Deployments_Billed` | `scripts/07_deployments/stateless_mark_billed/` |
| **Sync from Zoho Books** | `All_Customers` -> Multiple Records | Always | `sync_customers_from_books(Customers selected_customers)` *(Namespace: `customers_actions`)* | *None (In-place API sync)* | `scripts/02_customers/report_all_customers/` |
| **Sync New from Books** | `All_Customers` -> Multiple Records *(Collection)* | Always | `import_new_customers(Customers selected_customers)` *(Namespace: `customers_actions`)* | *None (Bulk insert missing Zoho Books contacts)* | `scripts/02_customers/report_all_customers/` |

- **Action Function 1 (`Bulk Deploy`)**: `scripts/02_customers/report_all_customers/5_1_All_Customers_customaction_open_bulk_deploy.deluge` — Launches `Bulk_Deploy_Devices` in full `"same window"` view pre-filled with `?Customer=<ID>&Return_Report=All_Customers`.
- **Action Function 2 (`Bill Customer`)**: `scripts/02_customers/report_all_customers/5_2_All_Customers_customaction_open_customer_billing.deluge` — Launches `Mark_Deployments_Billed` in full `"same window"` view pre-filled with `?Customer=<ID>&Return_Report=All_Customers`.
- **Action Function 4 (`Sell Devices`)**: `scripts/02_customers/report_all_customers/5_4_All_Customers_customaction_open_sell_devices.deluge` — Launches `Sell_Devices` in full `"same window"` view pre-filled with `?Customer=<ID>&Return_Report=All_Customers`.
- **Action Function 5 (`Sync New from Books`)**: `scripts/02_customers/report_all_customers/5_5_All_Customers_customaction_import_new.deluge` — Paginates active Zoho Books contacts and batch-imports up to 35 un-onboarded customers per run directly into `Customers`.
