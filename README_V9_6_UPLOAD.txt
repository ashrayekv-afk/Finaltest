KCN VERSION 9.6 — PRINTED ARTMAX PRIORITY

STANDARD ARTMAX RULE
--------------------
1. A plausible directly printed Belin/Ambrósio ARTmax is primary.
2. The ABCD progression-table ARTmax is the second direct source.
3. C / PPImax is a cross-check only.
4. A calculated ARTmax may be used as the final fallback only when:
   - no direct ARTmax is readable, and
   - the labeled-panel and exact-box PPImax readings agree within 0.12.
5. A calculation based on conflicting PPImax OCR can never replace a directly
   printed ARTmax.

FIXED EXAMPLE
-------------
C = 500
Printed ARTmax = 354
PPImax OCR reads = 3.0 and 4.1 (conflicting)

Version 9.6 retains ARTmax = 354.
The calculations from 3.0 or 4.1 appear only in the audit as rejected checks.

MINIMAL UPDATE
--------------
Replace:
- kcn_dual_calculator_app.py
- pentacam_component_index.html
- pentacam_component_app.js

Then reboot Streamlit and press Ctrl + Shift + R.

Main app: Version 9.6
Extractor footer: Version 2.7
