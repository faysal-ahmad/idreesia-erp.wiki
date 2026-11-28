# Security

The **Security** module is used by the security team to run events, register and check visitors, review face-recognition alerts from the security cameras, and control who has access to these features. You will only see the menu items you have been given permission for.

The sidebar groups the screens into the sections below.

---

## Event Management

### Events

An event is a gathering (with a name and a date) for which karkuns are given duties.

**The events list** shows each event's name, date and how many karkuns are assigned to it. Click **Reload Data** (the circular arrow) to refresh the list.

**Create an event**

1. Open **Events** and click **New Event**.
2. Enter the event name and pick the event date.
3. Click **Save**.

An event can be deleted (trash icon) only while it has no karkuns assigned to it.

<!-- screenshot: Events list with the New Event button -->

**Open an event** by clicking its name. It has two tabs:

- **General Info:** change the event name or date.
- **Karkuns:** the people assigned to the event and their duties.

#### Karkuns tab

The table shows each karkun's name, city, CNIC, contact number, duty and duty detail.

**Add karkuns to an event**

1. In the *Filter by duty* box, choose the duty you want to give. The box also shows how many karkuns already have each duty.
2. Click **Add Karkuns**, then search for and select a karkun. You must choose a duty first, otherwise the button stays disabled.
3. Repeat for each person.

Other actions on this tab:

| Action | What it does |
|--------|--------------|
| **Edit Duty Detail** | Select one or more rows, then add a short note about their duty (for example, a gate number) |
| **Print Cards** | Opens a print page of karkun cards for the selected rows (name, photo, duty and a barcode) |
| **Print List** | Opens a print page listing name, city, CNIC, contact number and duty details |
| Remove (people icon at the end of the row) | Takes a karkun off the event |

On the card print page, tick **Show Urdu Duty Name** to print the duty name in Urdu. Click **Print Cards** to print, or **Back** to return.

If you click **Print Cards** without selecting anyone, the page shows blank cards for the chosen duty.

**Old events are locked.** Once an event is more than 30 days in the past, you can no longer add or remove karkuns, edit duty details, or print cards and lists for it.

<!-- screenshot: Karkuns tab of an event with the duty filter -->

### Scan Karkun Card

Use this screen to check a karkun's event card. Scan the barcode on the printed card with a barcode scanner. The screen shows the event name and date, plus the karkun's card (name, photo and duty). If the barcode is not recognized, a "No records found" message appears.

### Setup

Setup holds the lists that events draw on. Each list works the same way: the list shows a **Name** and an **Urdu Name**, you add a new item with the new button (a small form opens), and you click a name to edit it.

| Screen | What it holds |
|--------|---------------|
| **Event Duties** | The duties a karkun can be given at an event |
| **Langar Dishes** | The dishes that can be served |
| **Langar Locations** | The places where langar is served |

An item can be deleted (trash icon) only if it has never been used.

---

## Visitors

### Registration

This is the starting point when a visitor arrives. Find the visitor first, so that nobody is registered twice. There are three ways to search:

- **Manual CNIC:** type the CNIC number and click the search button.
- **Scan CNIC:** use the CNIC scanning control to read the card.
- **Search by Picture:** take a photo of the person's face. The system shows up to five closest matches, best first, each with a percentage match.

Each result is a card with the visitor's photo, name, CNIC, parent's name, phone numbers and city / country. Click a card to open that visitor's registration. If nothing is found, you will see "No records found against scanned CNIC" or "No matching registration found for this photo".

If the person is not registered, click **New Visitor Registration**.

<!-- screenshot: Visitor Registration search screen with result cards -->

**Register a new visitor**

1. Click **New Visitor Registration**.
2. Fill in the form. It is divided into sections:
   - *Personal Information:* name, S/O (parent's name), age and CNIC number.
   - *Contact Information:* mobile number, home number, city, country, current address and permanent address.
   - *Ehad & Education:* ehad duration, R/O (reference name), education and means of earning.
   - *Additional Information:* tags, criminal record and other notes.
3. Save. The visitor's record opens so you can add a photo and a stay.

Name, S/O, city, country, ehad duration and R/O are required.

### Visitor List

A searchable list of all registered visitors (including karkuns who have visited).

- Use **Filter** to narrow the list by name, CNIC number, phone number, city, ehad duration, additional info (has notes, has criminal record), last-updated period and tag. The active filters appear as chips under the toolbar.
- Click **New Visitor** to register someone, or **Scan CNIC** to go to the registration search screen.
- Click a visitor to open their record.
- Row actions let you open the visitor's **stay history** (in a side panel, where you can also add a stay), see their **audit logs**, and delete them. Only a super admin can delete a visitor.
- The gear button offers **Download Selected** and **Download All** (a CSV file of visitors) and **Upload CSV Data**.

**Upload CSV Data:** choose a CSV file of visitors and save. A message tells you how many records were imported and how many were ignored.

#### Editing a visitor

Opening a visitor shows two tabs.

*General Info* has the same sections as the registration form, with the visitor's photo beside the personal details. Use the picture area to add or replace the photo. If the visitor has a criminal record or other notes on file, a warning appears inside *Additional Information* (red for criminal record, orange for other notes), and the section is marked with a coloured dot. Read these notes before allowing a stay.

*Stay History* lists the visitor's stays (see below).

### Stays

A stay records that a visitor has been allowed to stay overnight. Stays are managed from a visitor's **Stay History** (either the tab on the visitor, or the side panel opened from the Visitor List).

**Add a stay**

1. Open the visitor's stay history and click the new-stay button.
2. Enter **Num of Days** (at least 1), **Stay Allowed By**, and the **Stay Reason**. **Stay Allowed By** suggests names that have been used before.
3. Choose the **Duty Participation** (a duty, and a shift under it).
4. Click **Add Stay**.

The stay starts today. If you add it after 6 PM, it starts tomorrow. A visitor cannot have two active stays that start on the same day.

The stay reasons are: Nishast Duty, Nishast Duty (CO), Team Visit, Team Visit (CO), Security Duty, Waiting for Letter Response and Construction Duty.

The stay list shows the stay details (number of days and dates), the reason and the duty / shift. Row actions:

| Action | What it does |
|--------|--------------|
| Edit stay | Change the from and to dates, who allowed it, the reason and the duty |
| Cancel | Cancels the stay (you are asked to confirm). The stay stays in the list and is marked **Cancelled** with the date |
| Night Stay Card | Opens a printable card with the visitor's details and stay |
| Duty Card | Opens a printable duty card (shown only when the stay has a reason) |

On the card screen, click **Print** to print or close the card. A night stay card for a visitor with a criminal record is marked "(D)" in its title.

### Card Verification

Scan the barcode on a visitor's stay card. The screen shows the result in plain words:

- **Card Valid:** the stay is current.
- **Card Expired:** the stay dates have passed.
- **Card Cancelled:** the stay was cancelled.
- **Card Not Found:** the barcode is not recognized.

For a recognized card, the screen also shows the stay card and the visitor's photo, and an **Open Registeration** link that opens the visitor's record.

### Visitor Stay Report

A report of all stays, one row per stay, with the visitor's name, city / country, stay details, stay reason and who allowed it. Rows are highlighted for visitors who have a criminal record (red) or other notes (yellow).

- Use **Filter** to narrow it by start date, end date, name, city, stay reason and additional info. Click the column headings to sort.
- Click a visitor's name to open their record.
- Click a stay's detail to see a summary of that stay.
- Click a name in the **Allowed By** column to open **Fix Spelling**. Enter the corrected spelling, and every stay that used the old spelling is updated.

---

## Security Server

These screens show information from the security cameras' face-recognition system. The ERP only displays and manages this information; the recognition itself runs on a separate security server.

### Alerts

An alert is raised when the system recognizes the face of a person on a profile. Each alert has a snapshot, a time, the profile, the channel (camera), a similarity score and a review status.

Two views are available (switch at the top):

- **List:** every alert, newest first.
- **By Person:** one row per profile with the number of alerts, how many are not yet reviewed, and when the person was first and last seen. Click a row to expand it and see that person's alerts.

Next to the toolbar, **Last synced** tells you when the security server last sent data. If the server has been silent for a while, a warning appears.

Use **Filter** to narrow alerts by profile, channel, review status (Not Reviewed, Correct, False Positive), start date and end date. There is also a **Test Profiles** option; test profiles are hidden unless you tick it.

**Review an alert**

1. Click an alert to open it. You will see the captured frame and the profile's photos for comparison.
2. Click **Correct** if the match is right, or **False Positive** if it is wrong.
3. Click **Clear** if you want to remove your review.

Only users who can manage security server data can review alerts. Others can view them.

The gear button (for those who manage security server data) has **Create missing thumbnails**, which prepares small preview images that are missing.

<!-- screenshot: Alerts list with the alert detail window open -->

### Profiles

A profile is a person the cameras should watch for. The list has two tabs, **Live Profiles** and **Test Profiles**, and shows each person's name, number of photos and number of alerts (click the number to see those alerts).

Users who can manage security server data can:

- **New Profile:** enter the name. Tick **Test profile** for profiles used only to calibrate cameras.
- Edit a profile by clicking its name.
- Open **Photos** to add photos (JPG, PNG or WebP), choose which photo is the **Default**, or **Remove** a photo.
- Delete a profile. This also deletes its photos; its past alerts are kept.
- Use the gear button's **Create missing thumbnails**.

Other users can open a profile and its photos to look, but not change them.

### Channels

A channel is a camera. The list shows each camera's name, whether it is enabled, recognition rate, similarity threshold, minimum face size, minimum face quality and number of alerts.

Users who can manage security server data can:

- **New Channel:** enter the camera's name, host, port, path, user name and password, then the recognition settings. Hover or read the hint under each setting to see what it does. Leaving a setting blank uses the security server's default.
- Edit a channel by clicking its name. Leave the password blank to keep the current one.
- **Enable** or **Disable** a channel from the edit window (you are asked to confirm).
- Delete a channel. A channel that has alert history cannot be deleted.

### Usage

Shows how hard the security server is working. Pick a time range (from the last 30 minutes up to the last 30 days) to see:

- Summary tiles for the recognition workload, GPU, CPU and active channels.
- A table with one row per channel (frame size, frames read and processed per second, busy skips, faces skipped, read failures and reconnects).

Hover over a heading for a plain description. A warning appears beside **Data up to** if no usage data has arrived recently, which usually means the security server is down or cannot reach the ERP.

---

## Administration

### Permissions

Controls who may use the Security features. It has two tabs.

*Permissions:* each Security permission is listed with the users, user groups and committees that hold it. Use the icons on a row to **add a user**, **add a group** or **add a committee**, and click the small remove icon on a name to take it away (you are asked to confirm).

*User Groups:* a Security user group is a named set of people. Click **New User Group** (enter a name and an optional description), then use **Add user** on a group to add members. You can also edit or delete a group. Giving a permission to a group gives it to every member.

### Audit Logs

A record of changes made to visitors. Each row shows the visitor concerned, the time of the change, who made it and the values that changed. Use **Filter** to search by entity ID, and click a visitor entry to open their record. The log is read-only.

---

## Who can use what

Access is controlled by permissions that a Security administrator assigns on the **Permissions** screen.

| Permission | Allows |
|-----------|--------|
| View Visitors | Search for visitors, see their details and stays, scan cards, use the stay report |
| Manage Visitors | Register and edit visitors, add photos, create, edit and cancel stays, fix spellings, upload visitor CSV files |
| View Events | See events, their karkuns, and scan karkun cards |
| Manage Events | Add and remove karkuns on events, edit duty details, print cards and lists |
| Manage Setup Data | Create, edit and delete events, and manage event duties, langar dishes and langar locations |
| View Security Server Data | See alerts, profiles, channels and usage |
| Manage Security Server Data | Review alerts, and add, edit and delete profiles, photos and channels |
| Sync Security Server Data | Lets the security server send its data to the ERP (not used from a screen) |
| View Audit Logs | See the Security audit logs |
| Manage Security Permissions | Change who holds each Security permission, and manage Security user groups |

Deleting a visitor is limited to super admins.
