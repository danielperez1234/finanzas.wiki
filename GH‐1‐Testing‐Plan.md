# Manual QA Testing Plan: GH-1 — Return to movement history and update SnackBar text when editing an existing spend record

| Field | Value |
|-------|-------|
| **Ticket** | [GH-1](https://github.com/danielperez1234/finanzas/issues/1) — `fix(spends): return to movement history and update SnackBar text when editing an existing spend record` |
| **Branch** | `master` (uncommitted working tree diff against `origin/master`) |
| **Build** | `flutter run --debug` (or `build/app/outputs/flutter-apk/app-debug.apk` on Android) |
| **Platform** | Flutter Mobile (`Android` / `iOS`) |
| **Audience** | QA (Sections 1–12), Developers (Section 13) |
| **Date** | 2026-11-13 |
| **Scope Decisions** | Depth: *Standard (acceptance criteria + key negatives + BAU regression)* · Variants: *Both Android & iOS* · State variations: *All state variations that change behavior* (Resolved) |

---

## 2. How to Use This Page

- **QA Engineers**: Read **Sections 3–12**. Follow **Section 6 (QA Setup)** and **Section 7 (Run Order)** to execute the blocks sequentially with minimal data resets.
- **Developers**: Refer to **Section 13 (Developer-only)** for file paths, Hive box keys, and widget state details.

---

## 3. What This Plan Validates

- **Edit Mode SnackBar Text**: Editing an existing spend record from `historial` and tapping `Record` shows the SnackBar `'Money spend modified succesfully'` instead of `'Money spend recorded succesfully'`.
- **Edit Mode Auto-Navigation & List Refresh**: Saving an edited spend record automatically closes `Record Money Spend` and returns to `historial`, immediately reflecting the updated description, amount, or category color bar without duplicating the item or overwriting its original timestamp.
- **Create Mode BAU Preservation**: Opening `Record Money Spend` via the `+` button on `Dashboard de Finanzas` and tapping `Record` still clears `Description: *` and `Monto: *`, keeps the user on `Record Money Spend`, and displays `'Money spend recorded succesfully'`.
- **Form Validation & No-Regression BAU**: Form validation rules on `Record Money Spend`, swipe-to-delete in `historial`, and pull-to-refresh totals on `Dashboard de Finanzas` (`Total de Gastos del Mes Actual:` and `Hoy:`) continue to work on both Android and iOS.

---

## 4. Test Catalog

Use these exact sample entities during test execution. Notice that both the spend form and the category form share the AppBar title `Record Money Spend`; steps always specify how you navigate there from `Dashboard de Finanzas`.

### Sample Spend Types (Categories)

| Label in Steps | `Name: *` | Color Slider (`HuePicker`) | Usage |
|----------------|-----------|----------------------------|-------|
| **Category A** | `Comida` | Green (default slider position) | Initial category for new spend records |
| **Category B** | `Transporte` | Blue / Purple (move slider right) | Secondary category to test changing category in edit mode |

### Sample Spend Records

| Label in Steps | `Description: *` | `Monto: *` | `Tipo de Gasto` (`Type`) | Counts toward `Hoy:`? | Counts toward `Total de Gastos del Mes Actual:`? |
|----------------|------------------|------------|--------------------------|-----------------------|--------------------------------------------------|
| **Spend 1 (Initial)** | `Almuerzo` | `120.50` | `Comida` (Green) | Yes (`$120.50`) | Yes (`$120.50`) |
| **Spend 1 (Edited)** | `Almuerzo Ejecutivo` | `150.00` | `Transporte` (Blue) | Yes (`$150.00`) | Yes (`$150.00`) |
| **Spend 2 (BAU Create)** | `Cafe` | `45.00` | `Comida` (Green) | Yes (`+$45.00`) | Yes (`+$45.00`) |

---

## 5. Flags & Config Matrix

| Flag / config (QA name) | Where to set it | Required state | Variations to test | Used in blocks | Default if missing |
|-------------------------|-----------------|----------------|--------------------|----------------|--------------------|
| **Active Spend Types in storage** | `Dashboard de Finanzas` → `Spend Types` → `+` button | `ON` (≥ 1 category created) | `2 categories created` (`Comida`, `Transporte`) | `0`, `A`, `B`, `C` | `Tipo de Gasto` dropdown has no selectable options; form cannot pass `'The type is mandatory'` validation |
| **Spend Form Mode (Create vs Edit)** | Navigation path: `Dashboard de Finanzas` → `+` FAB (**Create**) vs `Dashboard de Finanzas` → `Ver Historial de Movimientos` → tap list item (**Edit**) | Has variations | `Create Mode (new record)`, `Edit Mode (existing record)` | `0`, `A`, `B`, `C` | `Create Mode` (empty fields, generates new ID & current date/time, stays on screen after save) |
| **Persisted Spend Records in `historial`** | Created via `Record Money Spend` | Has variations | `0 records`, `1+ records (today)` | `0`, `A`, `B`, `C` | Empty list in `historial`; `$0.00` on `Dashboard de Finanzas` |

### Block to Flag / State Mapping

| Block | Active Spend Types | Spend Form Mode | Persisted Spend Records | Platform |
|-------|--------------------|-----------------|-------------------------|----------|
| **Block 0 (Smoke)** | 2 (`Comida`, `Transporte`) | Create → Edit | 0 → 1 record | Primary (Android or iOS) |
| **Block A (Edit Mode Variations & Cancel)** | 2 (`Comida`, `Transporte`) | Edit Mode | 1 record (`Spend 1`) | Primary (Android or iOS) |
| **Block B (Validation Negatives in Edit Mode)** | 2 (`Comida`, `Transporte`) | Edit Mode | 1 record (`Spend 1`) | Primary (Android or iOS) |
| **Block C (BAU Regression, Lifecycle & Cross-Platform Parity)** | 2 (`Comida`, `Transporte`) | Create & Edit Mode | 1–2 records | Android & iOS |

---

## 6. QA Setup

1. **Build and launch the app** on an Android emulator/device or iOS simulator:
   ```bash
   flutter run --debug
   ```
2. **Start from clean app data** (uninstall the app or clear app storage in device settings before starting Block 0 so `historial` starts empty).
3. **Seed the 2 required Spend Types (`Comida` and `Transporte`)**:
   - On `Dashboard de Finanzas`, tap `Spend Types`.
   - Tap the `+` floating action button (opens `Record Money Spend` for Spend Types).
   - Enter `Comida` in `Name: *`, leave the color slider on Green, and tap `Record`.
   - Enter `Transporte` in `Name: *`, drag the color slider to Blue/Purple, and tap `Record`.
   - Tap the top-left Back arrow twice to return to `Dashboard de Finanzas`.
4. **Resetting between blocks**:
   - Blocks `0` → `A` → `B` → `C` are designed to chain continuously without clearing storage.

---

## 7. Run Order

`0A → 0B → A1 → A2 → A3 → B1 → B2 → C1 → C2 → C3 → C4`

---

## 8. Test Blocks

### Block 0: Smoke (Create & Edit Happy Path)

**Setup:** Fresh app install with 2 Spend Types created (`Comida` [Green] and `Transporte` [Blue]), `0` spend records in `historial`, starting on `Dashboard de Finanzas`.

| Case | Steps | Validates | Why it matters | Expected (QA) |
|------|-------|-----------|----------------|---------------|
| **0A** | 1. On `Dashboard de Finanzas`, tap the `+` floating action button.<br>2. In `Record Money Spend`, enter `Almuerzo` in `Description: *`.<br>3. Enter `120.50` in `Monto: *`.<br>4. Open `Tipo de Gasto` (`Type`) and select `Comida`.<br>5. Tap `Record`. | Creating a new spend record (`Create Mode`) clears text inputs, stays on screen, and displays the creation SnackBar. | Ensures BAU creation workflow is intact so users can enter multiple new spends in a row. | - SnackBar at bottom reads `'Money spend recorded succesfully'`.<br>- Screen remains on `Record Money Spend`.<br>- `Description: *` and `Monto: *` fields are cleared. |
| **0B** | 1. Tap the Back arrow to return to `Dashboard de Finanzas`, then tap `Ver Historial de Movimientos`.<br>2. In `historial`, tap the `Almuerzo` (`$120.50`) item.<br>3. Verify `Description: *` is pre-filled with `Almuerzo`, `Monto: *` with `120.5`, and `Tipo de Gasto` with `Comida`.<br>4. Change `Description: *` to `Almuerzo Ejecutivo` and tap `Record`. | Editing an existing spend record (`Edit Mode`) shows the modification SnackBar, pops back to `historial`, and refreshes the item. | Core fix for GH-1: prevents users from getting stuck on a cleared form with a misleading message after editing. | - SnackBar reads `'Money spend modified succesfully'`.<br>- `Record Money Spend` closes automatically and returns to `historial`.<br>- The item in `historial` immediately displays `Almuerzo Ejecutivo` with subtitle `$120.50` (still 1 item total). |

---

### Block A: Edit Mode Field Variations, Timestamp Preservation & Back Navigation

**Setup:** Continuing from Block 0 on `historial` with 1 record (`Almuerzo Ejecutivo`, `$120.50`, `Comida` [Green]). Note the `dd/MM/yyyy\nhh:mm` timestamp shown on the right side of the row.

| Case | Steps | Validates | Why it matters | Expected (QA) |
|------|-------|-----------|----------------|---------------|
| **A1** | 1. In `historial`, tap `Almuerzo Ejecutivo`.<br>2. Change `Monto: *` to `150.00`.<br>3. Change `Tipo de Gasto` dropdown from `Comida` to `Transporte` (Blue).<br>4. Tap `Record`. | Editing amount and category in `Edit Mode` updates the existing record in place without altering its original date/time or creating a duplicate row. | Financial history accuracy depends on edits mutating the existing record ID and keeping original transaction dates. | - SnackBar reads `'Money spend modified succesfully'`.<br>- App returns to `historial`.<br>- The single row now shows a Blue leading bar, title `Almuerzo Ejecutivo`, subtitle `$150.00`, and the **same** `dd/MM/yyyy\nhh:mm` date/time as before. |
| **A2** | 1. In `historial`, tap `Almuerzo Ejecutivo`.<br>2. Without changing any field, tap `Record`. | Saving an existing spend record without modifications still pops cleanly to `historial` and shows the modified SnackBar. | Tapping `Record` when reviewing an item should not leave the user stranded on a cleared form. | - SnackBar reads `'Money spend modified succesfully'`.<br>- App returns to `historial` and `Almuerzo Ejecutivo` (`$150.00`) remains unchanged. |
| **A3** | 1. In `historial`, tap `Almuerzo Ejecutivo`.<br>2. Change `Description: *` to `Cambio Descartado` and `Monto: *` to `999.99`.<br>3. Tap the top-left Back arrow (or system back gesture) **without** tapping `Record`. | Backing out of `Record Money Spend` in `Edit Mode` discards unsaved changes. | Users must be able to cancel an edit without corrupting their saved spend record. | - App returns to `historial` with no SnackBar.<br>- The item still displays `Almuerzo Ejecutivo` and `$150.00`. |

---

### Block B: Form Validation Negatives in Edit Mode

**Setup:** Continuing from Block A on `historial` with 1 record (`Almuerzo Ejecutivo`, `$150.00`, `Transporte` [Blue]).

| Case | Steps | Validates | Why it matters | Expected (QA) |
|------|-------|-----------|----------------|---------------|
| **B1** | 1. In `historial`, tap `Almuerzo Ejecutivo`.<br>2. Clear `Description: *` completely so it is empty.<br>3. Tap `Record`. | Empty `Description: *` in `Edit Mode` blocks saving and stays on `Record Money Spend`. | Prevents overwriting a valid spend record with an empty description and prematurely popping the screen. | - Red validation text `'Description is mandatory'` appears under `Description: *`.<br>- No SnackBar is shown, and the app stays on `Record Money Spend`. |
| **B2** | 1. Restore `Description: *` to `Almuerzo Ejecutivo`.<br>2. Clear `Monto: *` and tap `Record` (observe error).<br>3. Enter `abc` into `Monto: *` and tap `Record`.<br>4. Tap the Back arrow to return to `historial`. | Empty or non-numeric `Monto: *` in `Edit Mode` blocks saving and keeps the original record intact. | Prevents invalid amounts from corrupting monthly/daily spend totals. | - When empty: validation text `'The income is mandatory'` appears.<br>- When `abc`: validation text `'try with a valid number'` appears.<br>- No SnackBar is shown, screen does not pop on `Record`, and after tapping Back, `historial` still shows `$150.00`. |

---

### Block C: BAU Regression, Lifecycle & Cross-Platform Parity (Android & iOS)

**Setup:** Continuing from Block B with `Almuerzo Ejecutivo` (`$150.00`, today's date) in `historial`.

| Case | Steps | Validates | Why it matters | Expected (QA) |
|------|-------|-----------|----------------|---------------|
| **C1** | 1. Tap the Back arrow from `historial` to return to `Dashboard de Finanzas`.<br>2. Pull down from the top of `Dashboard de Finanzas` to trigger pull-to-refresh. | Edited spend amounts are accurately reflected in `Dashboard de Finanzas` monthly and daily summary cards after refresh. | Editing a spend record must update the user's financial totals, not just the history list UI. | - `Total de Gastos del Mes Actual:` displays `$150.00`.<br>- `Hoy:` displays `$150.00`. |
| **C2** | 1. Fully close (terminate) the app from the OS app switcher and relaunch it.<br>2. On `Dashboard de Finanzas`, tap `Ver Historial de Movimientos`.<br>3. Observe restored state. | Edited spend records persist in local Hive storage across cold restarts. | Ensures the edit was written to disk under the existing key rather than held only in memory. | - `Dashboard de Finanzas` loads with `Total de Gastos del Mes Actual:` = `$150.00` and `Hoy:` = `$150.00`.<br>- `historial` displays `Almuerzo Ejecutivo` (`$150.00`). |
| **C3** | 1. In `historial`, swipe `Almuerzo Ejecutivo` from right to left (`endToStart`).<br>2. Navigate back to `Dashboard de Finanzas` and pull down to refresh. | Swipe-to-delete in `historial` still deletes an edited spend record and updates totals to zero. | BAU regression check for `historial` list interactions alongside tap-to-edit. | - `Almuerzo Ejecutivo` is removed from `historial`.<br>- After pull-to-refresh on `Dashboard de Finanzas`, both `Total de Gastos del Mes Actual:` and `Hoy:` display `$0.00`. |
| **C4** | Repeat **0A** and **0B** on the secondary platform (iOS Simulator if Block 0 ran on Android, or Android Emulator if Block 0 ran on iOS). | Android and iOS parity for `Navigator.pop` and `SnackBar` behavior when editing a spend record. | Ensures route popping and `ScaffoldMessenger` SnackBar hand-off between `Record Money Spend` and `historial` behave identically on both platforms. | - On both Android and iOS, saving an edit shows `'Money spend modified succesfully'`, pops back to `historial`, and refreshes the edited row immediately. |

---

## 9. Acceptance-Criteria Traceability

| Ticket Scenario / Requirement (GH-1) | Covering Case IDs |
|--------------------------------------|-------------------|
| **AC 1**: When editing an existing spend (`widget.spendRecord != null`), tapping `Record` shows SnackBar `'Money spend modified succesfully'` (matching `SpendTypeRecordView`). | `0B`, `A1`, `A2`, `C4` |
| **AC 2**: When editing an existing spend (`widget.spendRecord != null`), tapping `Record` automatically pops back to `historial` (`Navigator.pop`) so the list refreshes immediately. | `0B`, `A1`, `A2`, `C4` |
| **AC 3**: When creating a new spend record (`widget.spendRecord == null`), keep current behavior (clear fields, stay on `Record Money Spend`, show `'Money spend recorded succesfully'`). | `0A`, `C4` |
| **BAU / Negatives**: Validation in edit mode, cancel navigation, Hive persistence, dashboard totals refresh, and swipe-to-delete. | `A3`, `B1`, `B2`, `C1`, `C2`, `C3` |

---

## 10. Parity / Regression Map

| Surface / Area | BAU Behavior Checked | Case IDs |
|----------------|----------------------|----------|
| **`Record Money Spend` (Create Mode)** | Reached via `+` FAB on `Dashboard de Finanzas`; clears `Description: *` and `Monto: *`, stays on screen, shows `'Money spend recorded succesfully'`. | `0A` |
| **`historial` (`SpendsListView`)** | Tapping an item opens `Record Money Spend` pre-populated; returning triggers `SpendsListDataRequested` refresh; swiping right-to-left deletes the item. | `0B`, `A1`, `C3` |
| **`Dashboard de Finanzas` (`HomeView`)** | Pull-to-refresh recalculates `Total de Gastos del Mes Actual:` and `Hoy:` using the modified spend amount. | `C1`, `C2`, `C3` |
| **Android vs iOS Parity** | Back stack pop transition and SnackBar display on parent/current `ScaffoldMessenger` work identically on Android and iOS. | `C4` |

---

## 11. UI Reference

| Screen / Element | User-Facing Text / Gesture |
|------------------|----------------------------|
| **Dashboard Screen** | AppBar: `Dashboard de Finanzas` · Cards: `Total de Gastos del Mes Actual:`, `Hoy:` · Buttons: `+` (FAB), `Spend Types`, `Ver Historial de Movimientos` · Gesture: Pull down to refresh |
| **Movement History Screen** | AppBar: `historial` · Row format: color bar (left), `<description>` (title), `$0.00` (subtitle), `dd/MM/yyyy\nhh:mm` (trailing) · Gestures: Tap row to edit, swipe right-to-left to delete |
| **Spend Record / Edit Screen** | AppBar: `Record Money Spend` · Fields: `Description: *`, `Monto: *`, `Tipo de Gasto` (`Type`) · Button: `Record` |
| **SnackBars** | Create mode: `'Money spend recorded succesfully'` · Edit mode: `'Money spend modified succesfully'` |
| **Validation Messages** | Empty description: `'Description is mandatory'` · Empty amount: `'The income is mandatory'` · Non-numeric amount: `'try with a valid number'` · Empty type: `'The type is mandatory'` |

---

## 12. Open Questions

- None — all expected behaviors are explicitly specified in [GH-1](https://github.com/danielperez1234/finanzas/issues/1) and verified against `lib/features/senpends/presentation/views/spend_register_view.dart` and `lib/features/spend_type/presentation/views/spend_type_record_view.dart`.

---

## 13. Developer-Only Reference

- **Changed File**: `lib/features/senpends/presentation/views/spend_register_view.dart` (`SpendRecordView` / `_SpendRecordViewState._recordIncome`)
  - Uses `widget.spendRecord != null` to branch the `SnackBar` message between `"modified"` and `"recorded"`.
  - Calls `if (widget.spendRecord != null && mounted) { Navigator.pop(context); }` immediately after showing the `SnackBar`.
- **Caller Refresh Hook**: `lib/features/senpends/presentation/views/spends_list_view.dart` (`SpendsListView`) awaits `Navigator.push(...)` on line 59 and dispatches `bloc.add(SpendsListDataRequested())` on line 68 as soon as `SpendRecordView` pops.
- **Hive Storage**:
  - Spend records box: `HiveKeys.spendRecords` (`'spendRecords'`), adapter `SpendRecordHiveAdapter` (`typeId: 0`). Keyed by `SpendRecord.id` (`Uuid().v4()` on create, `widget.spendRecord!.id` on edit).
  - Spend types box: `HiveKeys.spendTypes` (`'spendType'`), adapter `SpendTypeHiveAdapter` (`typeId: 1`).