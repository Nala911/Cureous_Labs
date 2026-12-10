# Cureous PRS — Script Error Tracer & Debugging Guide

This guide explains how runtime errors are captured across Cureous PRS Deluge scripts and how to copy-paste them directly to Antigravity for instant fixes.

---

## 1. Architecture Rules (`GEMINI.md` Law 5)

In Zoho Creator, **Form Workflows** (`On Load`, `On User Input`, `On Validate`, `On Success`) do **not** support `try-catch` or `return`. Therefore:
- Business logic, database mutations, and API integrations live in **Standalone Deluge Functions** (`scripts/functions/`, Namespace: `Default`) inside `try { ... } catch (e) { ... }` blocks.
- When an error occurs, `catch (e)` calls `thisapp.format_error_log(...)` to build a structured **`[CUREOUS SCRIPT ERROR]`** diagnostic block.
- Calling form workflows check `_error` (maps) or non-empty error strings, `alert` only on failure (silent on success), and block invalid saves (`cancel submit` in `On Validate`).
- Report Custom Actions cannot call `alert`; they log `[CUREOUS SCRIPT ERROR]` to Creator Developer Logs via `info`.

```text
[CUREOUS SCRIPT ERROR]
Function : handle_swap_devices
File     : scripts/functions/handle_swap_devices.deluge
Trigger  : Swap_Devices -> Submit -> On Click
Line     : 181
Type     : Runtime Exception
Message  : Null value encountered
Context  : Deployment=389472900000481234 | Control_Unit=null | ...
```

---

## 2. How to Retrieve an Error Log

### Scenario A: Form / Stateless Wizard Error (`alert` popup)
1. Click **Submit** or change the field that triggered the alert.
2. Select all text inside the dialog (`Ctrl+A`, `Ctrl+C`).
3. Paste the `[CUREOUS SCRIPT ERROR]` block directly into Antigravity.

### Scenario B: Background / Post-Save / Report Action Error (`info` log)
1. In Zoho Creator, open **Settings -> Developer Space -> Logs** (or check the Deluge Script Builder test console).
2. Copy the latest `[CUREOUS SCRIPT ERROR]` block.
3. Paste it directly into Antigravity.

---

## 3. Standard Standalone Function Pattern

```deluge
string example_handler(int target_id)
{
    err_msg = "";
    try
    {
        // Business logic here
    }
    catch (e)
    {
        ctx = "target_id=" + target_id;
        err_msg = thisapp.format_error_log("example_handler", "scripts/functions/example_handler.deluge", "Form -> Submit -> On Click", "" + e.lineNo, "" + e.type, "" + e.message, ctx);
    }
    return err_msg;
}
```
