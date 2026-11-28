# HR - Employees

The **HR - Employees** module is where HR manages the people who are paid staff: hiring them, tracking their job and employment history, leave, loans and salary advances, bonuses and monthly salary sheets. You will only see the menu items you have been given permission for.

Every employee is also a karkun (a person record). Karkun-only work, such as duty planning and attendance, lives in the separate **HR - Karkuns** module.

The sidebar has these entries:

| Menu item | What it is for |
|-----------|----------------|
| Employees | The list of employees, and each employee's record |
| Leaves | Leave requests for all employees |
| Loans | Loans and salary advances |
| Write-offs | Requests to write off money an employee still owes |
| Bonuses | Bonus runs (for example Eid bonuses) |
| Salary Sheets | The monthly salary list |
| Setup > Jobs, Leave Types, Bonus Types | The lists the rest of the module relies on |
| Administration > Audit Logs, Permissions | History of changes, and who can do what |

---

## Employees

### The employees list

The list shows each employee's name, CNIC number, contact number, job, shift, status and who they report to. Click a name to open the employee's record. Use **Filter** to narrow the list by:

- Name
- CNIC number
- Phone number
- Blood group
- Job
- Status: Probation, Probation ending in 30 days, Confirmed

The filters you apply appear as small tags above the list. Remove a tag to drop that filter, or click **Clear all**. The reload button next to **Filter** refreshes the data.

The status column shows **Probation** (with the date it runs until) or **Confirmed**.

Each row has three small icons:

- **Print:** a printable employee form
- **Audit Log:** the history of changes made to this employee
- **End Employment:** see "End an employee's employment" below

Tick one or more rows and use the settings (gear) button to **Print Selected** or **Download Selected**.

<!-- screenshot: Employees list with the Filter popover open -->

### Add (hire) an employee

An employee must already be a karkun. You pick an existing karkun and hire them.

1. Open **Employees** and click **Add Employee**.
2. Search for and select the karkun. Only karkuns who are not currently employees are offered.
3. In the **Add Employee** window, fill in:
   - **Start Date** (today by default)
   - **Job**, and a **Shift** if the job has shifts
   - **On Probation** (on by default) and **Probation Ends**. The end date is pre-filled from the default probation length (see Setup > Jobs) and follows the start date until you change it yourself.
   - **Remarks** (optional)
4. Click **Add Employee**.

If the karkun worked here before, the window is titled **Rejoin** instead. It tells you when they were previously employed until and starts a new employment period.

### An employee's record

Opening an employee shows these tabs.

**General Info.** Personal details in three sections: *Personal Information* (name, S/O, age, CNIC number, blood group, date of death), *Contact Information* (mobile number, home number, email, city/mehfil, current and permanent address) and *Ehad & Education* (ehad duration, R/O, education, means of earning). The employee's picture is on the right. Either a CNIC number or a mobile number is required. Click **Save** to keep your changes.

**Employment Info.** The employee's current job situation:

- *Employment:* status, job, shift, start date, and the probation end date or confirmation date. The action buttons for the employee are here (see below).
- *Schedule & Reporting:* the employee's **Shift** (limited to the shifts of their job), their **Working Days**, and **Reports To** (use **Clear reports to** to remove it). Working days matter because only working days count as leave.
- *Dates & Bank Details:* the dates, and **Bank Account Details**.

**History.** A timeline, newest first, of everything that happened to the employee's employment: Joined, Rejoined, Confirmed, Job changed and Exited, with the date, details and any remarks.

**Leaves.** Leave balances and requests for the employee (see "Leaves" below).

**Loans & Bonuses.** The employee's loans (the heading shows how much they owe, if anything) with a **New Request** button, and the bonuses they have received.

**Salary Sheets.** Month by month: salary, rashan, loan (opening, deduction, new, closing), other deduction, arrears and net payment.

**File Attachments.** Upload and remove documents for the employee.

<!-- screenshot: Employment Info tab showing status and action buttons -->

### Confirm an employee after probation

1. Open the employee, go to **Employment Info**.
2. Click **Confirm**.
3. Check the **Confirmation Date** (pre-filled with the planned probation end), add remarks if you like, and click **Confirm**.

### Change an employee's job

1. On **Employment Info**, click **Change Job**.
2. Choose the **New Job** (and a **Shift** if it has shifts), set the **Effective Date**, add remarks if you like, and click **Change Job**.

The change shows up in the History tab.

### End an employee's employment

1. Click **End Employment**, either on the **Employment Info** tab or from the icon in the employees list.
2. Enter the **Last Day** and choose a **Reason**: Resigned, Terminated, Retired, Deceased or Other. Add remarks if you like.
3. Click **End Employment**.

If the employee still owes money on loans, the window warns you, for example "This employee still owes ... on loans. Recover it from the final salary, record a repayment, or request a write-off." The warning does not stop you from ending the employment. The person stays a karkun.

A former employee shows a **Rejoin** button on the Employment Info tab.

---

## Leaves

### The leaves list

Shows every leave request, newest first, with the employee, leave type, dates, days, status and who HR checked with. The list opens showing **Submitted** requests, because that is what HR needs to act on. Use **Filter** to narrow it by:

- Status: All, Submitted, Approved, Rejected, Cancelled
- Leave type
- Dates

A warning icon next to the days means the request goes over the employee's balance.

### Enter a leave request

1. Open **Leaves** (or an employee's **Leaves** tab) and click **New Leave Request** (**New Request** on the employee's tab).
2. Select the **Employee** (not asked on the employee's own tab).
3. Choose the **Leave Type** and the **Dates**. The window tells you how many working days this is for that employee.
4. For a single day, you can switch on **Half Day**.
5. Add a **Reason** if you like, then click **Save**.

Only the employee's working days are counted. If the request goes over the balance, you still save it but see a warning.

### A leave request

Open a request from the list to see the leave details (employee, job, type, dates, working days, reason, status) and a **Check With** section. It shows whom the employee **Reports To** with their phone numbers, and who **HR Checked With**. Checking is optional and never required before approval.

| Button | Who sees it | What it does |
|--------|-------------|--------------|
| Record Check / Update Check | Staff who can manage leaves, on submitted requests | Records who HR checked with, the date and remarks |
| Approve | Staff who can approve leaves, on submitted requests | Approves the request. If it exceeds the balance you are asked "Approve anyway?" |
| Reject | Staff who can approve leaves, on submitted requests | Rejects it. You can give a reason (optional) |
| Cancel Leave | Staff who can manage leaves, on submitted or approved requests | Cancels it after you confirm "Cancel this leave request?" |

### Leave balances and adjustments

On an employee's **Leaves** tab, pick a **Year** to see:

- *Balances:* for each leave type, Entitled, Carried (carried forward from last year), Adjusted, Used, Pending (submitted but not yet approved) and Remaining. Remaining is shown for paid leave types only.
- *Requests:* the employee's requests for that year.
- *Adjustments:* manual changes to a balance. Click **Add Adjustment**, choose the leave type, enter the **Days** (positive adds days, negative takes them away) and a **Reason**. You can delete an adjustment after confirming.

---

## Loans

Loans are money lent to employees. A **Salary Advance** is a kind of loan that is recovered in one deduction.

### The loans list

Shows each loan's employee, type (Loan or Salary Advance), amount, outstanding balance, installment and status. A **Migrated** tag marks loans carried over from the old salary sheets. **Filter** by status (Requested, Approved, Rejected, Cancelled, Active, Settled, Written Off) and type.

### Request a loan

1. Click **New Loan Request** on the Loans page (or **New Request** on an employee's Loans & Bonuses tab).
2. Select the **Employee**. If they already owe money, a warning shows how much, but you can continue.
3. Choose the **Type**, enter the **Amount** and the **Monthly Installment**.
4. Optionally choose the **First Deduction** month (by default, the month after it is paid out) and a **Reason**.
5. Click **Save**.

### A loan's life

A loan moves through these steps. Nothing is deducted from salary until the loan has been paid out.

1. **Requested.** The request can be edited (**Edit Request**) or cancelled (**Cancel Loan**).
2. **Approved** or **Rejected.** An approver clicks **Approve** (after confirming "Approve this loan?") or **Reject** (with a reason).
3. **Paid out.** After approval, click **Record Paid Out** and enter the **Paid Out On** date, and optionally the **First Deduction** month. The loan becomes **Active**.
4. **Active.** Installments are taken from the monthly salary. While a loan is active you can:
   - **Record Repayment:** enter the amount, date and remarks. When the balance reaches zero the loan becomes **Settled**.
   - **Reschedule:** change the **Monthly Deduction**, or pause deductions with **Deduct From** (a later month pauses deductions until then).
   - **Request Write-off:** see below.

A loan page also has a **Ledger** tab (every payout, repayment and write-off with its running balance) and a **Write-offs** tab.

### Write-offs

Writing off means giving up on money an employee still owes. It needs its own approval, because it is a loss to the organization.

1. Open an active loan and click **Request Write-off**. Enter the **Amount** (up to what is owed now) and a **Reason**. Only one write-off request can be waiting at a time.
2. The request appears under **Write-offs** in the sidebar with the status Requested. Staff who manage loans can **Edit** or **Cancel Request**.
3. Someone with write-off approval opens it and clicks **Approve** or **Reject**. If the amount is the full balance, approving "writes off everything owed and closes the loan". If it is less, the message says how much will still be owed and deductions continue on the rest.

If salary deductions reduced the balance in the meantime so that the request is now larger than what is owed, a warning appears and it cannot be approved until the amount is changed.

---

## Bonuses

Bonuses are grouped into **bonus runs**, such as "Eid ul Fitr 2027". A run gives a bonus line to every employee who was employed in the run's month.

### The bonuses list

Shows each run's name, month, amount, how it is paid, number of employees, total and status (Draft, Approved, Paid, Cancelled). **Filter** by status, type and year.

### Create a bonus run

1. Click **New Bonus Run** on the Bonuses page.
2. Fill in:
   - **Bonus Type**, **Month** and **Name** (for example "Eid ul Fitr 2027")
   - **Worked Out As:** a multiple of salary, or a fixed amount. Then enter **Times Salary** or **Amount Each**. These are pre-filled from the bonus type.
   - **Paid:** either *Paid separately* or *With salary*. For *With salary*, choose the **Salary Month** the bonus is added to.
   - **Remarks** (optional)
3. Click **Save**. The run starts as a **Draft** with a line for everyone employed that month.

### Work on a run

On the run's page you see the run details and a table of bonuses (employee, job, salary, bonus, remarks, and paid status once approved).

While the run is a **Draft**, staff who manage bonuses can:

- Edit or remove any person's bonus line
- **Add Person** to the run
- **Edit Run** to change its settings
- **Recalculate** all the lines from current salaries (you are warned that your changes to the lines are lost)

Then:

| Step | Button | Who |
|------|--------|-----|
| Approve the run (locks the lines) | Approve | Staff who can approve bonuses |
| Pay a run that is paid separately | Mark Paid, with the **Paid On** date | Staff who manage bonuses |
| Print signature receipts (separate runs) | Receipts | Anyone who can see the run |
| Stop the run (while Draft or Approved) | Cancel Run | Staff who manage bonuses |

For a run paid **with salary**, approving it adds each bonus to that person's salary for the chosen month, and the run is marked paid once every line is on a salary. If someone has no salary that month, their line shows "Not on salary yet" and you can pay it separately with **Pay separately**. Cancelling an approved with-salary run removes the bonuses from the salaries they were added to.

---

## Salary Sheets

The monthly salary list for all employees.

- Use the arrow buttons or the month picker to move between months. The **All jobs** drop-down limits the list to one job.
- Columns: Name, Salary, Rashan, Loan (Opening, Deduction, New, Closing), Other Deduction, Arrears and Net Payment. Amounts shown in orange differ from last month, and hovering shows last month's value.
- Net payment includes any bonuses that were added with salary, and loan installments are deducted automatically.

### Create the month's salaries

1. Pick the month.
2. Click **Actions** > **Create Missing Salaries**. Records are created for employees who do not have one yet, and a message tells you how many.

### Edit a salary

The edit and delete icons on a row are available for the current month and the month before it. In the edit window you can change **Salary**, **Rashan**, **Other Deduction** and **Arrears**, and set how much to deduct from each of the employee's loans (you cannot deduct more than is owed). Opening, new and closing loan, and any bonuses, are shown for reference and cannot be edited here.

### Other actions

The **Actions** menu also offers:

- **Download as CSV**
- **Print Salary Receipts** and **Print Rashan Receipts** for the selected rows
- **Delete Selected Salaries** and **Delete All Salaries** (current month only, after you confirm)

<!-- screenshot: Salary Sheets list with the Actions menu open -->

---

## Setup

### Jobs

The list of jobs, showing each job's name, description, shifts and number of employees. Add a job with **New Job**, open one to edit its name and description, and delete jobs that are not needed (after confirming). Opening a job also shows its **Shifts**: add, edit or delete shifts, each with a **Shift Name**, **Start Time** and **End Time**.

The **Employment Settings** button on the Jobs page sets the **default probation length (months)** that pre-fills the probation end date when someone is hired.

### Leave Types

The kinds of leave employees can take. Click **New Leave Type** to add one. For each type you set the **Name**, **Days per Year**, whether it is **Paid** (only paid types warn when a request goes over the balance), whether it can **Carry Forward** unused days to the next year (with an optional **Carry Forward Limit**), and whether it is **Active**. The list shows Name, Days / Year, Paid, Carry Forward and Status. Add, edit or delete types here.

### Bonus Types

The kinds of bonus, such as Eid ul Fitr. Click **New Bonus Type** to add one. For each type you set the **Name**, **Worked Out As** (multiple of salary or fixed amount), the **Times Salary** or **Amount**, and whether it is **Active**. These values pre-fill new bonus runs, and each run can change them. Add, edit or delete types here.

---

## Administration

### Audit Logs

A read-only history of changes made to employees and related records, such as employment events, job shifts and leave types. Open it from the sidebar, or from the **Audit Log** icon on an employee row to see that employee only.

### Permissions

Shows who holds each HR - Employees permission. It has two tabs:

- **Permissions:** each permission with the users, user groups and committees that hold it. Use the icons to add or remove a user, a group or a committee.
- **User Groups:** named sets of users. Create a group, edit it, add users to it or delete it. Giving a permission to a group gives it to everyone in the group.

---

## Who can use what

Access to these screens is controlled by permissions that an administrator assigns:

| Permission | Allows |
|-----------|--------|
| View Employees | See employees and salary sheets |
| Manage Employees | Add, edit and manage employees and salary sheets |
| Manage Employees Setup Data | Manage jobs, shifts, leave types, bonus types and other employee setup data |
| View Leaves | See leave requests and balances |
| Manage Leaves | Enter and cancel leave requests, record whom HR checked with, and adjust balances |
| Approve Leaves | Approve or reject leave requests |
| View Loans | See loans, salary advances, their repayments and write-offs |
| Manage Loans | Request, pay out, reschedule and record repayments of loans and salary advances, and request write-offs |
| Approve Loans | Approve or reject loans and salary advances |
| Approve Loan Write-offs | Approve or reject write-offs |
| View Bonuses | See bonus runs and the bonuses in them |
| Manage Bonuses | Create bonus runs, adjust them before approval, mark them paid and cancel them |
| Approve Bonuses | Approve bonus runs |
| View Audit Logs | See the Audit Logs page |
| Manage Permissions | See who holds each permission, and add or remove users and groups |
