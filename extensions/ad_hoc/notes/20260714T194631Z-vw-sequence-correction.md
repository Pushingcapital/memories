# VW Bus sequence correction and workbook sync hold

Date: 2026-07-14

- The current whole-vehicle removal/reassembly authority is `Eli_VW_Whole_Vehicle_Removal_Reassembly_Ledger_2026-07-14.csv`, SHA-256 `282bce477ff8a0125f53b7d60f15616814ebef99d63a51d56afedca43f05325e`.
- The ledger validates with 31 operations, 22 fields, 20 blocked operations, one explicit photo gap, 12 future-photo warnings and zero errors.
- Door-local legacy `RB*` labels are subledger aliases only; `WX-050` reconciles the left-door pilot and does not repeat mirror or glass removal already controlled by earlier whole-vehicle rows.
- The locked closeout order is `WX-200` Carpet David interior installation, then `WX-190` John Glass final glass/seals/trim, followed by `WX-210` final exterior fittings.
- Multi-plate rows use the complete labeled-plate PDF/hash, applicable holds are enumerated, and sun-visors are explicit in the interior-access lane.
- The XLSX workbook remains reviewable, but its `Removal_Ledger` sheet is on explicit sync hold because the sanctioned spreadsheet runtime did not return. Do not use that sheet for physical execution until corrected CSV import, recalculation, render QA and export succeed.
- Combined owner-review binder SHA-256 is `7bf058762069569912d39920d96be156f05d943ecd0b63bba9a55335066562bd`; it visibly identifies the workbook sync hold.
- No external action, purchase, booking, dispatch, Drive/NotebookLM write, vector write, provider mutation, deployment or paid compute was performed.
