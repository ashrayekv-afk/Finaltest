KCN VERSION 9.5 — MULTI-SOURCE CONSTRAINT ENGINE
=================================================

FAST UPDATE (for an existing Version 9.4 repository)
----------------------------------------------------
Replace these three files:
1. kcn_dual_calculator_app.py
2. pentacam_component_index.html
3. pentacam_component_app.js

FULL CLEAN DEPLOYMENT
---------------------
Upload all application/model files in this folder to the repository root.
Streamlit settings:
- Branch: main
- Main file: kcn_dual_calculator_app.py
- Python: 3.13

WHAT VERSION 9.5 ADDS
---------------------
1. A and B are selected jointly rather than independently.
2. Raw A/B/C candidates are checked against the printed ABCD stage class.
3. A/B selection also uses the expected physiologic A > B relationship.
4. C is reconciled across KC-Staging, duplicate Topometric pachymetry, and Belin.
5. Kmax is reconciled across Topometric, Belin/Ambrósio, and ABCD progression.
6. ARTmax is calculated from cross-validated C / PPImax and compared with:
   - printed Belin ARTmax
   - ABCD progression-table ARTmax
7. BAD-D is read independently from:
   - the latest ABCD progression-table row
   - the final Belin D value
   The progression-table value is primary if the two disagree.
8. Current and legacy/history Continuum export formats remain supported.
9. Source-page previews, extraction audit, editable values, and mandatory
   confirmation remain available.

AFTER UPLOAD
------------
1. Commit changes.
2. Reboot the Streamlit app.
3. Close the old app tab.
4. Reopen and press Ctrl + Shift + R.
5. Confirm the main app shows Version 9.5 and the extractor footer shows Version 2.6.
