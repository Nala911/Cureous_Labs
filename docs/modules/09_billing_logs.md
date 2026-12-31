# MODULE 09: BILLING LOGS (INVOICE & PERIOD AUDIT LEDGER)

**Form Name**: `Billing Logs`  
**Form Link Name**: `Billing_Logs`  
**Default Report**: `All_Billing_Logs`  
**Purpose**: System-managed audit ledger storing every billed rental cycle and Zoho Books Draft Invoice reference per deployment. Enables instant visibility of all billed periods on `Deployments` & `Customers` Detail View Related Lists and acts as an idempotency lock preventing duplicate Zoho Books invoices for the same `(Deployment, Billing_Period)`.

---

## 1. Core Architectural Principles
- **Programmatic Write-Only Ledger**: Records are inserted automatically by `scripts/functions/handle_mark_deployments_billed.deluge` whenever deployments are marked billed (`"Mark as Billed"` -> `"Manual Reference"`, capturing `Rental_Rate`, `Discount`, `GST_Amount`, `Invoice_Amount`, and optional `Manual_Invoice_Ref` for `Fixed Monthly` and cycle dates for `Pay Per Use`) or waived on `Closed`/`Idle` deployments (`"Waive / Clear Pending"` -> `"Waived / Settled Zero"` at ₹0.00). `"Dry Run"` simulates Fixed Monthly previews with zero writes while live Zoho Books Draft Invoice creation activates in Phase 2. Standard operational users have Read-Only access.
- **Idempotency Guard**: Before advancing billing cycles, `validate_mark_billed_usages` walks `Previous_Deployment` swap chains and checks `Billing_Logs[Deployment in all_chain_ids]` to block re-billing an already logged `(Deployment, Billing_Period)` or overlapping custom date range (`Period_Start <= end && Period_End >= start`).
- **Direct Books India Traceability**: Stores `Books_Invoice_ID`, `Books_Invoice_Number`, and clickable `Books_Invoice_URL` (`https://books.zoho.in/app#/invoices/<invoice_id>`).

---

## 2. Field Specifications

| Field Label | Field Link Name | Type | Form UI Behavior / Constraints | Target Lookup | Referenced in Scripts | Cross-Module Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Customer** | `Customer` | Lookup | **System Populated / Read-Only** | `Customers` (`Customer_Name`) | `scripts/functions/handle_mark_deployments_billed.deluge` | Customer 360 invoice history Related List |
| **Deployment** | `Deployment` | Lookup | **System Populated / Read-Only** | `Deployments` (`Deployment_Summary`) | `scripts/functions/handle_mark_deployments_billed.deluge` | Deployment Detail View Related List & duplicate guard |
| **Billing Mode** | `Billing_Mode` | Single Line | **System Populated** (`"Fixed Monthly"` / `"Pay Per Use"`) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Historical commercial mode snapshot |
| **Billing Period** | `Billing_Period` | Single Line | **System Populated** (e.g. `"13 Sep 26 - 12 Oct 26"`) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Idempotency key paired with `Deployment` |
| **Period Start** | `Period_Start` | Date | **System Populated** | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Cycle start date |
| **Period End** | `Period_End` | Date | **System Populated** | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Cycle end date |
| **Rental Item** | `Rental_Item` | Lookup | **System Populated** (Optional for unmapped legacy/Pay Per Use) | `Rental_Items` (`Item_Name`) | `scripts/functions/handle_mark_deployments_billed.deluge` | Books service item snapshot |
| **Rental Rate** | `Rental_Rate` | Currency | **System Populated** (`null`/optional for Pay Per Use) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Base monthly rate billed |
| **Discount** | `Discount` | Currency | **System Populated** (Flat ₹ discount; `0.00` default for Fixed Monthly, `null` for Pay Per Use) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Pre-tax flat discount applied on cycle |
| **GST Amount** | `GST_Amount` | Currency | **System Populated** (`null`/optional for Pay Per Use) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | 5% GST billed on `(Rental_Rate - Discount)` |
| **Invoice Amount** | `Invoice_Amount` | Currency | **System Populated** (`null`/optional for Pay Per Use) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Total billed incl. GST |
| **Invoice Source** | `Invoice_Source` | Dropdown | **System Populated** (`"Books Draft (Auto)"`, `"Manual Reference"`, `"Waived / Settled Zero"`) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Distinguishes Books API Drafts, manual marks & waived zero settlements |
| **Books Invoice ID** | `Books_Invoice_ID` | Single Line | **System Populated** (Books `invoice_id` for API drafts) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Unique Zoho Books invoice primary ID |
| **Books Invoice Number** | `Books_Invoice_Number` | Single Line | **System Populated** (Books `invoice_number` or manual reference) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Human-readable invoice number (`INV-xxxxx`) |
| **Books Invoice URL** | `Books_Invoice_URL` | URL | **System Populated** (`https://books.zoho.in/app#/invoices/<Books_Invoice_ID>`) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | 1-click link to review Draft Invoice in Zoho Books India |
| **Billed Date** | `Billed_Date` | Date | **System Populated** (`Invoice_Date` for Books drafts, `zoho.currentdate` for manual) | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Date invoice was raised/recorded |
| **Notes** | `Notes` | Multi Line | **Optional System / Finance Note** | — | `scripts/functions/handle_mark_deployments_billed.deluge` | Stores billing notes or ward/bed context |

---

## 3. Workflows & Deluge Scripts
- Records are inserted programmatically from `scripts/functions/handle_mark_deployments_billed.deluge`.
- Optional UI safety workflow (Read-Only form / Admin-only manual edits) is configured via Creator Role Permissions.

---

## 4. Stateless Action Launchers (`All_Billing_Logs`)

| Action Button Label | Report & Placement | Condition | Launcher Function & Namespace | Target Stateless Form | Script Folder |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bill Next Cycle** | `All_Billing_Logs` -> Multiple Records *(Collection)* | Always | `open_billing_from_logs(Billing_Logs selected_logs)` *(Namespace: `billing_actions`)* | `Mark_Deployments_Billed` | `scripts/07_deployments/stateless_mark_billed/` |

- **Action Function**: `scripts/09_billing_logs/report_all_billing_logs/5_1_All_Billing_Logs_customaction_open_billing.deluge` — Launches `Mark_Deployments_Billed` in full `"same window"` view (`Return_Report=All_Billing_Logs`) and automatically pre-fills `?Customer=<ID>` whenever the selected billing logs belong to a single customer.
