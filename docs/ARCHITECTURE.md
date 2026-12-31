# CUREOUS PATIENT REPOSITIONING SYSTEM (PRS)
## Master Architecture & System Overview

**Domain**: Medical Device Manufacturing & Commercial Rentals (Dynamic Alternating Pressure Air Mattresses & Control Units)  
**Platform**: Zoho Creator (Enterprise/Professional) + Zoho Books Integration  
**Version**: 3.1.0 (Unit-Level Direct Intake Architecture)  

---

## 1. System Overview & Physical Product Architecture

The company manufactures and rents Patient Repositioning Systems (PRS)—dynamic alternating pressure air mattresses for bedridden patients to prevent pressure injuries and bedsores.

A clinically functioning system consists of **TWO independent physical components**:
1. **Control Unit (CU)**: The electronic pump module containing dual compressor pumps, micro-solenoid valves, a micro-controller PCB, alternating pressure sensors, and audible/visual clinical alarm systems.
2. **Overlay (Mattress)**: The clinical patient surface containing polyurethane (PU) air cells arranged transversely, an antimicrobial wipe-down waterproof cover, and a quick-deflate CPR emergency valve.

### Manufacturing & Lifecycle Independence
- **Independent Manufacturing**: Control Units and Overlays are manufactured, assembled, tested, and inventoried completely independently.
- **Dynamic Bedside Pairing**: They are **never** manufactured in fixed pairs. They are paired dynamically at the patient bedside during field deployment via Module 07 (`Deployments`).
- **Independent Maintenance & Swaps**: If a CU pump develops a valve failure on site, only the CU is replaced; the mattress remains untouched under the patient. `Deployments` accommodates single-component swaps seamlessly.

---

## 2. Clientele & Commercial Architecture

### Clientele
- **Hospitals / Institutions**: Bulk fleet rentals (e.g., 5 to 20+ systems deployed across ICUs and wards).
- **Homecare Patients**: Single system rental for home-bound individuals.

### Commercial Deployment & Direct Sales Tracking
- **Deployments (Module 07)**: Manages dynamic bedside pairing, customer allocation, rental/demo/idle states, and automatically synchronizes physical device state in `Devices` (`Device_State` and `Current_Customer`).
- **Warranty & CAMC (Module 10)**: Manages outright direct sales (`Sell_Devices`), default Standard Warranty as CAMC, and multi-year Extended CAMC renewals (`Extend_CAMC`) separately from Rental `Deployments`, locking sold hardware as `Device_State = "Sold"` with live `Sale_Date`, `Warranty_End_Date`, `Coverage_Valid_Till`, and `Coverage_Status` on `Devices`.

---

## 3. Hardware Product Models & Families (Module 08: Product Models)

Managed centrally through the **`Product Models`** (`Product_Models`) master catalog, providing a normalized relational source of truth for physical devices (`Devices`):
- **Altern4**: Standard alternating pressure 4-inch system (basic institutional tier).
- **Altern8**: Advanced alternating pressure 8-inch system.
- **Eturnal One**: Advanced micro-climate alternating pressure system with dynamic cycle timing.
- **Eturnal One with foam**: Premium tier featuring a safety foam underlay base to prevent patient bottoming-out during sudden power cuts.
- Hardware models are auto-derived dynamically from Serial Number prefixes during device intake by resolving against `Product_Models`, while remaining accessible as lookup choices for technicians.

---

## 4. Zoho Books Accounting & Invoicing Integration

The architecture maintains clean boundaries between Zoho Creator (operational hardware, customer allocation, and billing cadence tracking) and Zoho Books India (`https://books.zoho.in/app` financial ledger & statutory GST compliance). Using Zoho Creator's built-in System **Zoho Books** connection, Creator integrates directly across three workflows:

1. **Customers Onboarding (`Customers` — Module 02)**:
   - Creator pulls active customer contacts from Zoho Books via paginated API calls.
   - Creator stores `Customer_ID` (Books Contact ID), locks financial details, and prevents manual data entry errors.
2. **Rental Items Service Catalog (`Rental_Items` — Module 04)**:
   - Creator syncs active `"Rental..."` billing items from Zoho Books India (storing `Rental_Item_ID`, `Billing_Mode`, `Rate`, `HSN_SAC`, and optional `Product_Model`), while keeping `Product_Models` (Module 08) strictly for physical hardware names and serial prefixes.
   - Each Zoho Books Rental Item carries its own 5% GST tax rule in Books so invoice line items resolve CGST+SGST vs IGST automatically.
3. **Consolidated Draft Invoice Creation & Billing Audit (`Mark_Deployments_Billed` -> `Billing_Logs` — Module 09)**:
   - Finance manually triggers billing from `Mark_Deployments_Billed` (filtering `Next_Billing_From <= Today` by default, or manually expanding upcoming periods).
   - For **Fixed Monthly** rentals, Creator groups selected rows by Customer and calls `create_books_draft_invoice` (via the built-in System Zoho Books connection) to generate **one Draft Invoice (`status = "draft"`) per Customer** containing all selected rental items, billing period dates, Device serial numbers, and Ward/Bed `Notes`.
   - For **Pay Per Use** deployments (or external manual invoices), Finance uses **Mark Billed Only** with an optional manual invoice reference.
   - Every billed cycle is recorded in `Billing_Logs` (with `Books_Invoice_ID`, `Books_Invoice_Number`, and `Books_Invoice_URL`) as an idempotency lock preventing duplicate invoicing, while advancing `Deployments.Next_Billing_*` automatically.

---

## 5. User Roles & Permission Matrix

| Role | Customers | Devices | Deployments | Books Sync & Billing |
| :--- | :--- | :--- | :--- | :--- |
| **Administrator** | Full | Full | Full | Full |
| **Production / Assembly** | Read | Stages | No Access | No Access |
| **Warehouse Manager** | Read | Full | Create / Custody | No Access |
| **Biomedical QC Engineer** | Read | Read / Stages | No Access | No Access |
| **Field Service Tech** | Read | Read | Read / Swap | No Access |
| **Accounts Executive** | Create/Edit | Read | Edit Billing / View | Sync Contacts/Items & Draft Invoices |

---

## 6. Navigation & Stateless Utility Access Architecture

- **Zero Wrapper Pages**: Core workflows stay directly inside native Reports (`All_Devices`, `All_Deployments`, `All_Customers`, `All_Billing_Logs`) and primary forms without redundant embedded Page wrappers.
- **One-Way Decision Box Launchers**: Usual primary forms (`Devices` and `Deployments`) expose a lightweight Add-mode **Decision Box** (`Bulk_Mode`, default `false`; hidden on Edit and popup modals) that switches one-way via `openUrl(..., "same window")` to `Bulk_Create_Devices` and `Bulk_Deploy_Devices`. Target stateless forms stay clean without reverse navigation toggles.
- **Two-Tier Window Launch & `Return_Report` Standard**:
  - **Compact Wizards** (`Update_Device_Stage`, `Update_Device_Custody`, `Close_Deployments`, `Swap_Devices`) open in `"popup window"` and refresh/close via `Return_Report`.
  - **Heavy / Grid Wizards** (`Bulk_Create_Devices`, `Bulk_Deploy_Devices`, `Mark_Deployments_Billed`) open in full `"same window"` canvas with `?Return_Report=<Report>`, returning cleanly via `#Report:<Return_Report>` on Submit so multi-line grids and live previews never feel cramped in modals.
  - `All_Devices`: `Update Stage`, `Update Custody`, `Deploy Devices` (smart router: `<= 2` ready devices -> `Deployments`, `3+` or `2+ CU/OV` -> `Bulk_Deploy_Devices`).
  - `All_Deployments`: `Bulk Deploy` (single-customer auto-pre-fill), `Close Deployments`, `Swap Devices`, `Mark as Billed`.
  - `All_Customers`: `Bulk Deploy` and `Bill Customer` (pre-fills `?Customer=<ID>`).
  - `All_Billing_Logs`: `Bill Next Cycle` (pre-fills single Customer if selected logs share 1 account).
- **Sidebar Hygiene**: Selection-only wizards (`Update_Device_Stage`, `Update_Device_Custody`, `Close_Deployments`, `Swap_Devices`) are hidden from the sidebar; standalone creation/billing utilities (`Bulk_Create_Devices`, `Bulk_Deploy_Devices`, `Mark_Deployments_Billed`) sit directly under their parent module sections (`Devices`, `Deployments`).
