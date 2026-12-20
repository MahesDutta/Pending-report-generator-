PENDING REPORT GENERATOR

Files:
- Pending_Report_Generator.html: complete browser-based generator.

How to use:
1. Open the HTML file in Chrome/Edge with an internet connection (SheetJS is loaded from jsDelivr).
2. Upload RAW FROMAT DO PENDING.xlsx and RAW GROSS FORMAT.xlsx.
3. Click Generate Pending Reports.
4. Download PENDING OUTPUT.xlsx and PENDING DIA WISE FORMAT.xlsx.

Rules implemented:
- A DO line is treated as complete if delivery order number + normalized material is present in gross data.
- Fallback match: last four digits of vehicle number + normalized material.
- TMT RING / STIRRUPS RING is excluded.
- Unmatched eligible DO lines remain pending.
- Quantity comes from Delivery Quantity, falling back to Order Quantity only when Delivery Quantity column is unavailable.

Important:
Review the generated report before operational use. If a single delivery number contains several different material lines, this build matches at delivery-number + material level. The sample source files should be used to validate the intended matching policy before relying on totals.
