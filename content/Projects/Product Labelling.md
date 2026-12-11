tags: #powerquery #excel #labeling #automation
# Problem
Turning raw SKU stock exports into print-ready small product labels manually was slow and error-prone. Working directly from unfiltered stock sheets without standardized formatting or automated layout preparation risked manual typos, inconsistent text, and misfit labels on small print dimensions.

![[image1.png]]

# What I did
- **Data Extraction & Collection:** Pulled raw SKU master data from the inventory stock sheet (`Jumlah Stok Barang`) while keeping `Kode Barang` (SKU code), `Nama Barang` (product name), and stock columns intact.
- **Data Cleaning & Transformation (Power Query):** Loaded the source workbook, skipped header rows, promoted headers, set column data types (`Text` for SKU and product names, `Int64` for stock counts), filtered out empty rows, removed unneeded warehouse columns (`Gudang Distribusi`, `Gudang Retur`, `Gudang Sample`, and `Saldo`), and added a custom `Barcode` column (`"*" & [Kode Barang] & "*"`).
- **Label Generation & Formatting:** Mapped cleaned SKU and product name fields into a small-label layout, adjusted text sizing and line breaks to fit compact label dimensions legibly, and prepared the final output for printing/PDF export.

![[image2.png]]
![[image3.png]]
# Tools
Power Query · Microsoft Excel (`.xlsx`)
# Result
Converted raw SKU stock data into formatted, print-ready small product labels with standardized item details and barcode strings, cutting down manual preparation time and input errors.

![[image4.png]]
# Conclusion
Automating data filtering, column cleanup, and barcode formatting in Power Query before generating small-label layouts makes product labeling faster, more consistent, and much less prone to manual mistakes.
