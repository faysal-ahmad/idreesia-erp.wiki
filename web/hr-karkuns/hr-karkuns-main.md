# HR - Karkuns

The **HR - Karkuns** module is where HR manages karkuns and their duties: the karkun records, who is on duty where and when, daily attendance, and monthly attendance reports. You will only see the menu items you have been given permission for.

Paid staff (employees), their jobs, leave, loans and salaries are in the separate **HR - Employees** module.

The sidebar has these entries:

| Menu item | What it is for |
|-----------|----------------|
| Karkuns | The list of karkuns, and each karkun's record |
| Duty Planning | Plan which team is on duty for each shift, day by day |
| Duty Attendance | Mark who was present, late or absent |
| Attendance Report | Monthly attendance totals, with printouts |
| Setup > Duties & Shifts, Teams | The duties, their shifts and locations, and the teams that serve them |
| Administration > Audit Logs, Permissions | History of changes, and who can do what |

---

## Karkuns

### The karkuns list

The list shows each karkun's name, CNIC number, contact number and duties. A duty is shown as the duty name and team name, for example "Langar - Team A". A "(CO)" in front means the karkun is a coordinator of that team. Click a name to open the karkun's record, or click a duty to go to the Teams screen. Use **Filter** to narrow the list by:

- Name
- CNIC number
- Phone number
- Blood group
- Duty / Shift

The filters you apply appear as small tags above the list. Remove a tag to drop that filter, or click **Clear all**. The reload button next to **Filter** refreshes the data.

Each row has these small icons:

- **Print:** a printable karkun form
- **Audit Log:** the history of changes made to this karkun
- **Delete:** deletes the karkun after you confirm "Are you sure you want to delete this karkun?"

Tick one or more rows and use the settings (gear) button to **Print Selected** or **Download Selected**.

<!-- screenshot: Karkuns list with the Filter popover open -->

### Create a new karkun

1. Open **Karkuns** and click **New Karkun**.
2. Fill in the form, which has three sections:
   - *Personal Information:* name, S/O, age, CNIC number, blood group
   - *Contact Information:* mobile number, home number, email, current address, permanent address
   - *Ehad & Education:* ehad duration, R/O, education, means of earning
3. Click **Save**. A message confirms "Karkun created".

### Add an existing person as a karkun

If the person is already in the system but is not a karkun yet, you do not need to enter them again.

1. Click **Add Karkun**.
2. Search for and select the person.
3. In the **Add ... as a Karkun** window, choose the **City/Mehfil**. Multan is pre-selected.
4. Click **Add Karkun**.

### A karkun's record

Opening a karkun shows three tabs:

- **General Info:** the same three sections as the new-karkun form (with **City/Mehfil** in the contact section) and the karkun's picture. Click **Save** to keep your changes.
- **Attendance Sheets:** the karkun's monthly attendance across all duties, newest month first. Each row shows the month, **Duty / Location / Shift**, **Days**, **Present**, **Late**, **Absent**, **Not Marked** and **Percentage**.
- **File Attachments:** upload and remove documents for the karkun.

---

## Duty Planning

Duty Planning decides which team is on duty for each shift at a duty location, and lets you make changes for individual days. Planning is done for one duty location at a time.

### Open a plan

1. Open **Duty Planning**.
2. In the **Duty** box, choose a duty and then one of its locations. Only duties that have locations are listed.
3. Use the date box to choose the first day to show, and the **3 Days** / **Week** switch to choose how many days you see.

The plan shows one column per day (today is highlighted). Within each day, each shift lists its team and the karkuns on duty. Team members are shown normally; people added just for that day are shown separately. If a shift has nobody, it says "None". If the duty has no shifts yet, a message tells you to add shifts to the duty first (see Duties & Shifts).

<!-- screenshot: Duty Planning week view for one duty location -->

### Set the team for a shift

1. On a future day, click the settings (gear) icon next to the shift name and choose **Set team (from tomorrow)**.
2. Choose a team (only teams of this duty are offered) and click **Save**.

A message confirms "Team saved. The change applies from tomorrow." The team keeps covering that shift every day from then on, until you set a different one.

### Change a single day

On a future day you can adjust who is on duty without changing the team:

- **Add karkun for this day:** click the gear icon next to the shift and choose it, then select a karkun.
- **Remove a team member for the day:** click the cross next to their name. They are shown as off for that day. Click the tick that replaces it to add them back.
- **Remove someone you added:** click the cross next to their name.

A team member who is only available on certain weekdays (see Teams) is left off the days they are not available.

### Locked days

Today and earlier days are locked. The plan for those days can no longer be changed, and the screen shows each karkun's attendance mark instead. Changing a team, or a team's members, only affects future days. To record attendance, use **Duty Attendance**.

---

## Duty Attendance

Duty Attendance uses the same screen layout as Duty Planning (choose a duty location, a start date and **3 Days** or **Week**), but it is for recording attendance.

- **Today:** each karkun on duty has an attendance mark you can click. Choose **Present**, **Late** or **Absent**. Choose **Clear** to remove a mark. An unmarked karkun shows as "Not set".
- **Earlier days:** the marks are shown but cannot be changed here.
- **Future days:** no marks are shown yet.

If the duty has no shifts, a message tells you to add shifts first.

Attendance can also be marked automatically. Karkuns can check in and out at the attendance kiosk using their face. The next morning, anyone on yesterday's duty who has no mark yet is marked from their check-in: no check-in means **Absent**, a check-in up to 15 minutes after the shift start (or earlier) means **Present**, and a later check-in means **Late**. If the shift has no start time, a check-in simply means **Present**. Marks you set by hand are never overwritten.

<!-- screenshot: Duty Attendance for today with the mark menu open -->

---

## Attendance Report

Monthly attendance totals, worked out from the daily attendance records.

### Run the report

1. Open **Attendance Report**.
2. Choose the month with the arrow buttons or the month picker.
3. In the duty box, choose a **duty**, then either **All locations** or one location, and optionally a **shift**.

The table has one row per karkun, location and shift, with **Name**, **Location**, **Shift**, **Days** (days on duty), **Present**, **Late**, **Absent**, **Not Marked** and **Percentage**. Percentage is present plus late days, divided by days on duty. Days that were never marked count against it.

### Download and print

Open the **Actions** menu:

- **Download as CSV**
- **Print** > **Naam-i-Mubarik Meeting Cards**, **Karkun Cards** and **Karkuns List**: these are printed for the rows you have ticked
- **Print** > **Attendance Sheet**: a printable sheet for the selected duty and month

---

## Setup

### Duties & Shifts

The list of duties, showing each duty's name, the committee responsible, its shifts, its locations and a description. Click **New Duty** to add one, click a duty's name to edit it, and use the delete icon to remove one (after confirming). A duty has a **Duty Name**, an optional **Committee** responsible for it, and a **Description**.

Expand a duty to manage its details:

- **Shifts:** click add to create a shift with a **Name**, **Start Time** and **End Time**. The list shows start, end and duration. Edit or delete shifts here.
- **Locations:** the places where the duty is performed. Add, edit or delete locations, each with a **Name**.

A duty only appears in Duty Planning and Duty Attendance once it has at least one location, and it needs shifts before you can plan or record attendance.

### Teams

A team is a group of karkuns that serves one duty. Click **New Team** to create one, with a **Name**, the **Duty**, a **Color** and a **Description**. The list shows each team's name (with its color), coordinators, duty and number of members.

To add members:

1. Click the **Add Member** icon on the team's row.
2. Select a karkun.
3. In the window that follows, choose the **Available days**. All days are selected by default; untick the days the person cannot serve. Click **Save**.

Expand a team to see its members with **Name**, **Available days**, **CNIC Number** and **Contact Number**. For each member you can change their available days, **Make Coordinator** (or **Remove as Coordinator**), or remove them from the team after confirming "Remove this person from the team?".

A team that is currently assigned to a shift in Duty Planning cannot be deleted.

---

## Administration

### Audit Logs

A read-only history of changes made to karkun records. Open it from the sidebar, or from the **Audit Log** icon on a karkun row to see that karkun only.

### Permissions

Shows who holds each HR - Karkuns permission. It has two tabs:

- **Permissions:** each permission with the users, user groups and committees that hold it. Use the icons to add or remove a user, a group or a committee.
- **User Groups:** named sets of users. Create a group, edit it, add users to it or delete it. Giving a permission to a group gives it to everyone in the group.

---

## Who can use what

Access to these screens is controlled by permissions that an administrator assigns:

| Permission | Allows |
|-----------|--------|
| View Karkuns | See karkuns, their duties and attendance, including the duty plan and the attendance report |
| Manage Karkuns | Add, edit and manage karkuns; also set teams for shifts, change a day's plan and mark attendance |
| Manage Karkuns Setup Data | Manage duties, shifts, locations, teams and other karkun setup data |
| View Audit Logs | See the Audit Logs page |
| Manage Permissions | See who holds each permission, and add or remove users and groups |
