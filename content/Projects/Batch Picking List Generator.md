tags: #python #excel 
# Problem
Compiling item lists required opening numerous Excel PO files individually, creating a time-consuming bottleneck. Without systematic item grouping for batch picking, the warehouse picking process remained slow and inefficient.

# What I did
Built a Python script to consolidate individual Excel PO files and export grouped batch picking lists into print-ready PDFs.
# Tools
Python (Pandas, PyInstaller/Executable) · Microsoft Excel (.xlsx) · PDF Generation Module

_Python packages that were used_
![[public/files/python_package_for_batch_picking.png]]

# Result

**Before**
Pickers received a separate picking list for each individual order or PO, leaving them with a stack of separate sheets. Without grouping overlapping items across orders, walking the warehouse to pick items one list at a time took extra steps and slowed down fulfillment.

![[public/files/pickinglist_before.png]]

**After**
All Excel PO files are processed at once and combined into a single, print-ready batch picking PDF, letting pickers collect grouped items in one flow.
![[public/files/pickinglist_after.png]]