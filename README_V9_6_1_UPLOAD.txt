KCN VERSION 9.6.1 — LEGACY DATE HOTFIX

WHY VERSION 9.6 FAILED
----------------------
The legacy-history parser called validDateParts() while reading filenames such
as *_od_04092020_143818_*.jpg. That helper was accidentally omitted during the
Version 9.6 merge, causing the browser error:

validDateParts is not defined

WHAT IS FIXED
-------------
- Restored strict legacy date validation and parsing.
- Legacy files such as 04092020_143818 are parsed correctly.
- Invalid calendar dates are rejected rather than silently rolled forward.
- Printed ARTmax priority from Version 9.6 is unchanged.
- Component version/cache key was changed so Streamlit loads the corrected JS.

MINIMAL UPDATE
--------------
Replace:
- kcn_dual_calculator_app.py
- pentacam_component_index.html
- pentacam_component_app.js

Then:
1. Commit the files.
2. Reboot the Streamlit app.
3. Close the old browser tab.
4. Reopen and press Ctrl + Shift + R.

Expected versions:
- Main app: 9.6.1
- Extractor footer: 2.7.1
