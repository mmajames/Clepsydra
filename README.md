# Clepsydra
Time Sheet Tracking for Admins and Employees.  Self Hosted with autosaving features.  AI Created using Gemini and ChatGPT with my input.
To use the file.  You can either host it on any website or you can download it and run it from your personal device.  
Default username is admin default password is admin123 to login.  Go to settings to add your company or personal information.  

================================================================================
CLEPSYDRA — TIMESHEET & PTO TRACKER
Basic User Guide & Instructions
================================================================================

1. GETTING STARTED & SIGNING IN
-------------------------------
- Open `biweekly_timesheet.html` in any modern web browser (phone, tablet, or desktop).
- All data is saved automatically in your browser's local storage. No internet
  connection is required after loading (except for Tailwind CSS / jsPDF CDN links).
- Default initial login:
    Username: admin
    Password: admin123
    Role:     Both (Admin + Employee)
- You can change the default admin username, email, cell number, password, and
  PTO allotments anytime under the "Users" button in the top navigation bar.


2. USER ROLES & PERMISSIONS
---------------------------
Clepsydra supports three roles:
- Employee : Can view, edit, and export only their own timesheets.
- Admin    : Can view all users' timesheets, approve/decline PTO requests,
             create/edit/remove users, and edit any employee's hours or notes.
- Both     : Full access to both personal timesheets and Admin controls.

Note on Admin Edits:
- When an Admin edits another employee's timesheet, the changed day cards, time
  dropdowns, and notes turn AMBER with an "EDITED BY ADMIN" badge.
- The next time the employee opens that timesheet, a Review Required banner
  appears so they can review the changes and click "Acknowledge & Mark Reviewed".


3. ENTERING HOURS & PAY PERIODS
-------------------------------
- Choose "Bi-Weekly" (14 days) or "Weekly" (7 days) in the top header card.
  Switching to Weekly automatically hides Week 2 and adjusts all totals.
- Select your "From Date (Fri)" — the "To Date (Thu)" updates automatically.
- For each day, enter Morning (In/Out), Afternoon (In/Out), and/or Emergency
  (In/Out) times in 15-minute increments.
- Regular (up to 40 hrs/week), Overtime (over 40 hrs/week), Emergency (ESC),
  and Combined Hours calculate live in the summary dashboard.
- Click "New Period" in the top bar to archive the current period and advance
  to the next week (+7 days) or bi-week (+14 days).


4. TIME OFF REQUESTS (HOLIDAY, VACATION & SICK)
-----------------------------------------------
- Each day card has three checkboxes: Holiday Pay, Vacation Pay, and Sick Pay.
  Checking a box automatically adds that day's hours to the corresponding total
  in the Time Off Requests (PTO) section above Week 1.
- You can also enter or adjust PTO request hours manually.
- Vacation and Sick Pay track Allotted vs. Remaining balances (turning red if
  a request exceeds the allotted amount).
- Holiday Pay is NOT allotted by default, but can be enabled as allotted hours
  inside Settings ("Enable Holiday Pay as allotted hours").
- Each user can have their own individual Vacation, Sick, and Holiday allotted
  hours set inside the "Users" modal (or updated in Settings for the active user).
- Use the "Decision" dropdown (Pending / Accepted / Rejected) to track approval.


5. PAYMENT STATUS & NOTES
-------------------------
- Check "Paid" in the Payment Status section to record that a timesheet has been
  paid, and enter details (e.g., Check #, Direct Deposit, Venmo, Cash, Date Paid).
- Payment Status appears in the History list, email body, CSV/XML exports, and
  at the top right of generated PDFs.


6. SETTINGS & COMPANY BRANDING
------------------------------
Click "Settings" in the top bar to configure:
- Company Name & Address (shown in the app header and on PDFs).
- Company Logo upload (PNG/JPG, replaces the default Clepsydra icon in the
  header and appears at the top left of generated PDFs).
- Vacation, Sick, and (optional) Holiday allotted hours for the active user.
- "Enable Holiday Pay as allotted hours" toggle (default: disabled).
- "Include Admin Approval / Signature line on PDF" toggle (default: enabled).


7. HISTORY, SEARCH & EXPORTS (CSV, XML, PDF)
--------------------------------------------
Click "History" in the top bar to browse archived timesheets:
- Filter by "From Date" / "To Date" range or search by name, username, or notes.
- Click "Load" to reopen any past timesheet, or "Delete" to remove it.
- Export buttons: CSV, XML, or PDF.
    - Unchecked "Export All": Exports only the periods matching your filter.
    - Checked   "Export All": Exports every saved period you have access to.


8. DOWNLOADING & EMAILING PDFs
------------------------------
- Click "Download PDF" in the bottom bar to save a Letter-sized (8.5" x 11") PDF.
- Click "Submit & Email PDF" to download the PDF and open a confirmation prompt
  with an "Open Mail App" link pre-filled with Primary Email, CC Email(s),
  subject, PTO status, and Payment Status. Attach the downloaded PDF to the
  email before sending.
================================================================================
