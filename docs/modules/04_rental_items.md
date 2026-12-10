# MODULE 04: RENTAL ITEMS (ZOHO BOOKS SERVICE CATALOG)

**Form Name**: `Rental Items`  
**Form Link Name**: `Rental_Items`  
**Default Report**: `All_Rental_Items`  
**Purpose**: Stores Zoho Books rental billing items synced from `https://books.zoho.in/app` (e.g., `Rental - Altern4™ - Daily`, `Rental - Altern4™ - Monthly`, `Rental - ETURNAL HOME- Monthly`, `Rental - ETURNAL Hospital™ - Daily`, `Rental - Eturnal One™ - Daily`, `Rental - Eturnal One™ - Monthly`) so deployments and Draft Invoice creation always use authoritative Books `item_id`s and rates without mixing commercial tiers into `Product_Models`.

---

## 1. Design Principle: Books-Synced Zero-Typing Item Onboarding
1. **Single Picker on Add**: User chooses `Item Name` from a dropdown dynamically loaded with active `"Rental..."` items from Zoho Books that are not yet onboarded in Creator.
2. **Auto-Derived Metadata**: Selecting `Item_Name` resolves `Rental_Item_ID` (Books `item_id`), `Billing_Mode` (`"Daily"` -> `"Pay Per Use"`, `"Monthly"` -> `"Fixed Monthly"`), `Rate`, `HSN_SAC`, `Description`, and optional `Product_Model` lookup automatically.
3. **Invoice GST Safety**: Each Zoho Books item already carries its 5% GST tax rate & SAC in Zoho Books India, so passing `item_id` when generating Draft Invoices lets Books apply intra-state CGST+SGST or inter-state IGST natively.

---

## 2. Field Specifications

| Field Label | Field Link Name | Type | Form UI Behavior / Constraints | Target Lookup | Referenced in Scripts | Cross-Module Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Item Name** | `Item_Name` | Dropdown | **User Entry** (Mandatory, Unique, Synced Books `"Rental..."` active items; Locked in Edit) | — | `scripts/04_rental_items/1_Rental_Items_onload.deluge`<br>`scripts/04_rental_items/2_1_Rental_Items_onuserinput_itemname.deluge`<br>`scripts/04_rental_items/3_Rental_Items_onvalidate.deluge` | Display label for `Deployments.Rental_Item` and `Billing_Logs.Rental_Item` |
| **Rental Item ID** | `Rental_Item_ID` | Single Line | **Hidden Background PK** (Mandatory, Unique, Books `item_id`, Read-Only) | — | `scripts/04_rental_items/1_Rental_Items_onload.deluge`<br>`scripts/04_rental_items/2_1_Rental_Items_onuserinput_itemname.deluge`<br>`scripts/04_rental_items/3_Rental_Items_onvalidate.deluge`<br>`scripts/functions/handle_mark_deployments_billed.deluge` | Passed as `item_id` in `zoho.books.createRecord("Invoices", ...)` |
| **Billing Mode** | `Billing_Mode` | Dropdown | **Auto-Derived & User Editable** (Mandatory; Choices: `"Fixed Monthly"`, `"Pay Per Use"`) | — | `scripts/04_rental_items/1_Rental_Items_onload.deluge`<br>`scripts/04_rental_items/2_1_Rental_Items_onuserinput_itemname.deluge`<br>`scripts/04_rental_items/3_Rental_Items_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_4_Deployments_onuserinput_billing_mode.deluge`<br>`scripts/07_deployments/form_deployments/2_9_Deployments_onuserinput_rental_item.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` | Filters `Deployments.Rental_Item` by selected `Billing_Mode` |
| **Rate** | `Rate` | Currency | **Auto-Populated & User Editable** (Synced from Books `item.rate`) | — | `scripts/04_rental_items/1_Rental_Items_onload.deluge`<br>`scripts/04_rental_items/2_1_Rental_Items_onuserinput_itemname.deluge`<br>`scripts/04_rental_items/3_Rental_Items_onvalidate.deluge`<br>`scripts/07_deployments/form_deployments/1_Deployments_onload.deluge`<br>`scripts/07_deployments/form_deployments/2_9_Deployments_onuserinput_rental_item.deluge`<br>`scripts/07_deployments/form_deployments/3_Deployments_onvalidate.deluge` | Auto-fills `Deployments.Rental_Rate` when `Fixed Monthly` |
| **HSN / SAC** | `HSN_SAC` | Single Line | **Disabled Context** (Read-Only, synced from Books `hsn_or_sac`) | — | `scripts/04_rental_items/1_Rental_Items_onload.deluge`<br>`scripts/04_rental_items/2_1_Rental_Items_onuserinput_itemname.deluge` | Statutory SAC/HSN reference |
| **Product Model** | `Product_Model` | Lookup | **Optional Auto-Matched Lookup** | `Product_Models` (`Product_Model_Name`) | `scripts/04_rental_items/1_Rental_Items_onload.deluge`<br>`scripts/04_rental_items/2_1_Rental_Items_onuserinput_itemname.deluge`<br>`scripts/functions/fetch_books_item_details.deluge` | Optional reference back to hardware family |
| **Description** | `Description` | Multi Line | **Optional Auto-Synced Context** (Pulled from Books `item.description`) | — | `scripts/04_rental_items/1_Rental_Items_onload.deluge`<br>`scripts/04_rental_items/2_1_Rental_Items_onuserinput_itemname.deluge` | Default item remarks |

---

## 3. Workflows & Deluge Scripts

### Workflow 1: On Form Load
- **File**: `scripts/04_rental_items/1_Rental_Items_onload.deluge` (calls `scripts/functions/get_unonboarded_books_items.deluge` and `scripts/functions/get_books_org_id.deluge`)
- **Trigger**: Created or Edited -> Form Actions -> On Load
- **Plain English Logic**:
  - Hides and locks `Rental_Item_ID`, and disables `HSN_SAC`.
  - In Add mode, invokes `get_unonboarded_books_items` (paginated active Books `"Rental..."` item fetch excluding already onboarded items inside `try-catch`) to populate `Item_Name`.
  - In Edit mode, locks `Item_Name` while keeping `Billing_Mode`, `Rate`, `Product_Model`, and `Description` editable.

### Workflow 2: On User Input (Item Name)
- **File**: `scripts/04_rental_items/2_1_Rental_Items_onuserinput_itemname.deluge` (calls `scripts/functions/fetch_books_item_details.deluge`)
- **Trigger**: Created or Edited -> Field Actions -> Item_Name -> On User Input
- **Plain English Logic**:
  - Guards against duplicate `Item_Name`, queries Zoho Books via `fetch_books_item_details` (`try-catch` protected), and fills `Rental_Item_ID`, `Billing_Mode`, `Rate`, `HSN_SAC`, optional `Product_Model`, and `Description`.

### Workflow 3: On Form Validate
- **File**: `scripts/04_rental_items/3_Rental_Items_onvalidate.deluge`
- **Trigger**: Created or Edited -> Form Actions -> On Validate
- **Plain English Logic**:
  - Enforces mandatory `Item_Name`, `Rental_Item_ID`, `Billing_Mode`, non-negative `Rate`, and uniqueness on `Item_Name` / `Rental_Item_ID`.

### Workflow 4: On Form Submission Success
- **File**: `scripts/04_rental_items/4_Rental_Items_onsuccess.deluge`
- **Trigger**: Created -> Form Actions -> On Success
- **Plain English Logic**:
  - Redirects cleanly to `All_Rental_Items`.
