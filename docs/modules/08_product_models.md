# MODULE 08: PRODUCT MODELS (HARDWARE CATALOG MASTER)

**Form Name**: `Product Models`  
**Form Link Name**: `Product_Models`  
**Default Report**: `All_Product_Models`  
**Purpose**: Central master catalog for medical device hardware product lines and models (`Altern4`, `Altern8`, `Eturnal One`, `Eturnal One Hospital`). Maintains physical hardware models, serial prefixes, and default direct-sale Warranty / CAMC pricing—rental billing rates remain managed separately in `Rental_Items`.

---

## 1. Core Principles & Architecture
- **Master Model Catalog**: Defines standard hardware families manufactured and distributed by Cureous Labs (e.g. `Altern4`, `Altern8`, `Eturnal One`, `Eturnal One Hospital`).
- **Separation of Hardware vs Commercial Billing**: `Product_Models` tracks only physical hardware classification; Zoho Books rental service items and billing rates live in Module 04 (`Rental_Items`).
- **Data-Driven Prefix Auto-Derivation**: Each model defines comma-separated `Serial_Prefix` codes (e.g., `ALT4,ALT` for `Altern4`, `ALT8` for `Altern8`, `ETO,ET` for `Eturnal One`) so serial numbers auto-resolve dynamically without code edits when launching new models, while preserving technician flexibility to select model variants.
- **Data-Driven Warranty & CAMC Defaults**: Each model stores optional `Standard_Warranty_Months` (default `12`) and `Annual_CAMC_Rate` (e.g., `20000` for `Eturnal One`, `15000` for `Altern4`) so `Warranty_CAMC`, `Sell_Devices`, and `Extend_CAMC` auto-populate coverage terms without hardcoding.

---

## 2. Field Specifications

| Field Label | Field Link Name | Type | Form UI Behavior / Constraints | Target Lookup | Referenced in Scripts | Cross-Module Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Product Model Name** | `Product_Model_Name` | Single Line | **User Entry** (Mandatory, Unique, Primary Identifier) | — | `scripts/functions/parse_device_serial.deluge`<br>`scripts/functions/generate_bulk_device_rows.deluge`<br>`scripts/functions/validate_bulk_device_rows.deluge`<br>`scripts/05_devices/form_devices/2_1_Devices_onuserinput_serialnumber.deluge`<br>`scripts/05_devices/form_devices/3_Devices_onvalidate.deluge` | Target display field for `Devices.Product_Model` and `Rental_Items.Product_Model` |
| **Serial Prefix** | `Serial_Prefix` | Single Line | **Optional Configuration** (Comma-separated uppercase serial prefixes, e.g. `ALT4,ALT`, `ALT8`, `ETO,ET`) | — | `scripts/functions/parse_device_serial.deluge`<br>`scripts/functions/generate_bulk_device_rows.deluge`<br>`scripts/functions/validate_bulk_device_rows.deluge` | Auto-derives `Devices.Product_Model` from `Serial_Number` without script changes |
| **Standard Warranty Months** | `Standard_Warranty_Months` | Number | **Optional Configuration** (Default `12`; included standard warranty duration on direct sale) | — | `scripts/10_warranty_camc/form_warranty_camc/2_3_Warranty_CAMC_onuserinput_control_unit.deluge`<br>`scripts/10_warranty_camc/form_warranty_camc/2_4_Warranty_CAMC_onuserinput_overlay.deluge`<br>`scripts/functions/generate_sell_device_rows.deluge`<br>`scripts/functions/validate_sell_device_rows.deluge` | Default Standard Warranty length in `Warranty_CAMC` & `Sell_Devices` |
| **Annual CAMC Rate** | `Annual_CAMC_Rate` | Currency | **Optional Configuration** (Base yearly Extended CAMC fee before GST, e.g. `20000` / `15000`) | — | `scripts/10_warranty_camc/form_warranty_camc/2_3_Warranty_CAMC_onuserinput_control_unit.deluge`<br>`scripts/10_warranty_camc/form_warranty_camc/2_4_Warranty_CAMC_onuserinput_overlay.deluge`<br>`scripts/functions/generate_sell_device_rows.deluge`<br>`scripts/functions/validate_sell_device_rows.deluge`<br>`scripts/functions/generate_extend_camc_rows.deluge`<br>`scripts/functions/validate_extend_camc_rows.deluge` | Auto-fills Extended CAMC rate in `Warranty_CAMC`, `Sell_Devices`, and `Extend_CAMC` |

---

## 3. Workflows & Deluge Scripts
- Standard native field properties enforce Mandatory and Unique constraints on `Product_Model_Name`.
- No custom form workflows required for catalog entry; `parse_device_serial` and bulk intake helpers dynamically match longest `Serial_Prefix` first.
