# FitGym Pro (HTML + Google Sheets)

## Files
- `index.html`: complete single-page HTML/CSS/JavaScript frontend.
- `Code.gs`: Google Apps Script backend.

## Google Sheet setup
1. Create a new Google Spreadsheet for this gym.
2. Open Extensions → Apps Script.
3. Replace the editor contents with `Code.gs`.
4. Save, select `setupGymSheets` and Run it once. Approve permissions.
5. Deploy → New deployment → Web app.
6. Execute as: Me. Access: Anyone (only for dummy-data testing; do not use this public setup for real member data).
7. Copy the Web App URL ending in `/exec`.
8. In `index.html`, replace `PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE` with that URL.
9. Upload `index.html` to the root of a GitHub repository and enable GitHub Pages.

## Tabs created
Members, Plans, Payments, Attendance, Expenses, Trainers, Settings.

## Notes
- The UI supports dashboard summaries, CRUD screens for records, basic reports, and CSV export.
- For Payments, select an existing Member ID and enter the member name manually for now. For Attendance, enter Member ID and member name.
- This is a starter implementation. It does not yet include user login, role-based permissions, automated membership expiry/renewals, PDF receipts, or production-grade authentication.
- The current frontend uses JSONP for reading and `no-cors` POST plus refresh for writes. The browser cannot inspect the POST response in this mode; test with dummy data and inspect Apps Script Executions if a write does not appear.
- Do not put real members' personal information in a publicly accessible test deployment. Add authentication and access controls before production.
