# Fiscal Dashboard

Front page linking the four MSPD-Fiscal dashboards (DDTx, Expenditure, Revenue, SOE). Each dashboard is password-protected separately.


## Sections
- `dashboards/` – Fiscal dashboards (password)
- `infographics/` – Fiscal infographics (password)
- `reports/` – รายงานด้านการคลังรายไตรมาส: per fiscal quarter (FY2558–FY2569, 47 quarters), the อนุฯ แมคโคร fiscal PPT (PDF) and the บทวิเคราะห์ด้านการคลัง + Box (PDF). Page encrypted with StatiCrypt (same password/salt as the other sections); PDFs in `reports/files/*.bin` are AES-CBC encrypted (16-byte IV + ciphertext) with the same StatiCrypt key and decrypted in the browser after login.
