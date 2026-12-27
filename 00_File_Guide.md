# Document-based folder map

The top-level folders are organized by document type. Product identifiers are kept one level below each document category so files for different parts stay grouped consistently without making product the primary folder structure.

- `00_RCM/96327905XT/` — product RCM deliverable; current workbook is a draft and contains no actual inspection readings.
- `01_PCP/96327905XT/` — PCP sources for 96327905XT.
- `01_PCP/Related_Products/BCMI207/` — PCP reference for BCMI207; not a current-product inspection input.
- `01_PCP/Related_Products/IK00522080/` — PCP reference for IK00522080; not a current-product inspection input.
- `02_CTF/96327905XT/` — CTF source documents.
- `03_Customer_Drawings/96327905XT/` — customer drawing.
- `04_PFMEA/96327905XT/` — PFMEA source.
- `05_Process_Flow/96327905XT/` — process flow source.
- `90_Simulations_Do_Not_Use/96327905XT/` — synthetic simulation workbook; explicitly not for inspection or release.
- `99_Temporary_Files/` — Excel lock/temp files; not source evidence.
- `.venv/` — local Python environment; left in place.

Only actual source and deliverable workbooks should be used as evidence. Related-product PCPs and simulated data must not be treated as 96327905XT inspection results.
