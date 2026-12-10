# MODULE 08: PRODUCT MODELS (HARDWARE CATALOG MASTER)

**Form Name**: `Product Models`  
**Form Link Name**: `Product_Models`  
**Default Report**: `All_Product_Models`  
**Purpose**: Central master catalog for medical device hardware product lines and models (`Altern4`, `Altern8`, `Eturnal One`, `Eturnal One Hospital`). Strictly maintains physical hardware models and serial prefixes—commercial billing rates are managed separately in `Rental_Items`.

---

## 1. Core Principles & Architecture
- **Master Model Catalog**: Defines standard hardware families manufactured and distributed by Cureous Labs (e.g. `Altern4`, `Altern8`, `Eturnal One`, `Eturnal One Hospital`).
- **Separation of Hardware vs Commercial Billing**: `Product_Models` tracks only physical hardware classification; Zoho Books rental service items and billing rates live in Module 04 (`Rental_Items`).
- **Data-Driven Prefix Auto-Derivation**: Each model defines comma-separated `Serial_Prefix` codes (e.g., `ALT4,ALT` for `Altern4`, `ALT8` for `Altern8`, `ETO,ET` for `Eturnal One`) so serial numbers auto-resolve dynamically without code edits when launching new models, while preserving technician flexibility to select model variants.

---

## 2. Field Specifications

| Field Label | Field Link Name | Type | Form UI Behavior / Constraints | Target Lookup | Referenced in Scripts | Cross-Module Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Product Model Name** | `Product_Model_Name` | Single Line | **User Entry** (Mandatory, Unique, Primary Identifier) | — | `scripts/functions/parse_device_serial.deluge`<br>`scripts/functions/generate_bulk_device_rows.deluge`<br>`scripts/functions/validate_bulk_device_rows.deluge`<br>`scripts/05_devices/form_devices/2_1_Devices_onuserinput_serialnumber.deluge`<br>`scripts/05_devices/form_devices/3_Devices_onvalidate.deluge` | Target display field for `Devices.Product_Model` and `Rental_Items.Product_Model` |
| **Serial Prefix** | `Serial_Prefix` | Single Line | **Optional Configuration** (Comma-separated uppercase serial prefixes, e.g. `ALT4,ALT`, `ALT8`, `ETO,ET`) | — | `scripts/functions/parse_device_serial.deluge`<br>`scripts/functions/generate_bulk_device_rows.deluge`<br>`scripts/functions/validate_bulk_device_rows.deluge` | Auto-derives `Devices.Product_Model` from `Serial_Number` without script changes |

---

## 3. Workflows & Deluge Scripts
- Standard native field properties enforce Mandatory and Unique constraints on `Product_Model_Name`.
- No custom form workflows required for catalog entry; `parse_device_serial` and bulk intake helpers dynamically match longest `Serial_Prefix` first.
