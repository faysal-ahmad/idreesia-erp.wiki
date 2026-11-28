# Admin

The **Admin** module is where administrators manage who can use the system, how the organization is laid out, and the reference data other modules rely on. Most staff never need it. You will only see the menu items you have been given permission for.

The sidebar groups the screens into the sections below.

---

## Access Management

### Users

A user is a login account for the system. Each user is linked to a karkun (a person record), so their name appears throughout the system.

**The users list** shows each user's email / user name / display name, karkun name, chat account, two-factor status and when they were last active. Use **Filter** to narrow the list by:

- Status: currently active, currently inactive
- Locked users, unlocked users
- Location
- Module access

<img src="images/users-list.png" alt="Users list" />

**Create a user**

1. Open **Users** and click the new-user button.
2. Choose the karkun this account belongs to.
3. Enter the email, user name and password, then save.

<img src="images/new-user-select-karkun.png" alt="Selecting a karkun for a new user" />
<img src="images/new-user.png" alt="New user form" />

**Edit a user** has two tabs.

*General Info* has the account information plus account-status controls:

- **Login:** a user is blocked after repeated failed login attempts. An admin can clear the block.
- **Two-Factor:** an admin can turn off two-factor authentication for a user, for example when they have lost their device.
- **Trusted Devices:** revoke a user's remembered devices so they have to sign in again.
- **Chat User ID:** create a chat account for the user if they don't have one.
- **Super Admin:** make a user a super admin, or remove those rights. A super admin has full access, so use this sparingly. Removing the rights leaves the user with only the permissions granted to them.
- **Service Account:** see Service Accounts below.

<img src="images/edit-user.png" alt="Edit user" />

*Permissions* is where you choose exactly what the user may see and do. Tick the permissions that apply and click **Save**. A user only sees the modules and screens their permissions allow.

<img src="images/edit-user-permissions.png" alt="Edit user permissions" />

An administrator can also reset a user's password from the edit page.

### Service Accounts

Service accounts are logins that are not tied to a person. They are created from the **Service Accounts** list, which shows each account's user name and display name.

### User Groups

A user group is a named set of permissions. Instead of ticking permissions one user at a time, put users in a group and give the group the permissions.

1. Open **User Groups** and create a new group.
2. On the *General Info* tab, name the group.
3. On the *Permissions* tab, tick the permissions the group gets.

### Security Logs

A record of sensitive actions in the system. Use **Filter** to narrow it by user, operation, source or time. Each row shows the time, the user, the operation, who performed it, the source and the details. Logs are read-only.

---

## Organization Management

### Organization Locations

This is the organization's structure, as a tree. Each location has a type:

| Type | Meaning |
|------|---------|
| Root | Top of the tree |
| Country | A country |
| Zone / Group | A zone or group of cities |
| City | A city |
| Mehfil | A mehfil location |

Locations sit inside other locations (for example, a mehfil inside a city). When you pick a **parent location**, the system only offers parent types that make sense for the type you chose.

**Create a location:** click **New Location**, enter the name and type, and select a parent.

Opening a location shows these tabs:

- **General Info:** name, type and parent.
- **Users:** the users attached to the location. Use **Add user** to attach someone.
- **Mehfil Details** (mehfil locations): the mehfil's coordinates. Use **Set location** to look up an address and pin the mehfil on a map.
- **Permissions:** the feature permissions each user holds at this location.

The location list also shows each location's **Committees** and **Observers**.

**Committees** belong to a location. From a location's committee list you can create a **New Committee**, delete one, or **move it to another location**. Each committee has members with a role:

| Role | Meaning |
|------|---------|
| Member | A regular member |
| Coordinator | Leads the committee |
| Guest | A guest, not a regular member |
| Observer | Can observe the committee's data |
| Inherited Observer | Observes it because they observe a parent location |

A committee's *Features* screen lists the features that can be enabled for it, with a description of each.

**Observers** are people who can observe the data of all committees in the locations below theirs. Add them from the location's observers list with **Add Observer**, and remove them from the same list.

### Mehfil Templates

Templates define the standard list of **duties** a mehfil can have (each with a name and description). Add, edit or delete duties here. A duty that a mehfil is already using can't be deleted.

---

## Reference Data

### Cities

The list of cities, with each city's region, the area it is on the periphery of, and counts of mehfils, members and karkuns. Add, edit and delete cities here.

### People Tags

Labels you can attach to people records. The list shows each tag's name and the modules it applies to. You can add, edit and delete tags.

### Free Form Data

Editable value lists, with a tab for **Cities** and one for **Countries**. You can rename values here.

---

## Configuration

### Facial Recognition

Settings that control how face matching behaves. Only a **super admin** can change them. There is a tab for each of the three places face recognition is used:

- **People Registration:** capturing a person's face when they are registered
- **People Search:** finding a person by face
- **Self-Attendance:** marking your own attendance by face

Each tab has an **image quality** setting and (for search and self-attendance) a **match** setting. Click the information icon next to a setting to see what it does.

---

## Data Management

### Deleted People

People who have been deleted from the system. You can review them and **permanently delete** the selected ones. A permanent delete cannot be undone.

### Duplicate People

Finds people who appear to be entered more than once. There are two views: **Duplicate CNICs** and **Duplicate Phone Numbers**. Each row shows the person's name, CNIC, phone numbers, how many people share the value, their relationships and when they were last updated. Select the duplicates and delete them.

---

## Scheduled Jobs

Background tasks that run automatically.

- **Job Definitions:** the list of jobs, whether each is enabled, and its schedule. You can edit a job's schedule or click **Run Now**.
- **Jobs Dashboard:** the current state of each job: status, last run, next run and any failures. A failed job can be retried.
- **Job Logs:** a history of what happened when jobs ran, including errors.

---

## Who can use what

Access to these screens is controlled by permissions that an administrator assigns:

| Permission | Allows |
|-----------|--------|
| View / Manage Users and Groups | See, or create and edit, users and groups |
| View Security Logs | See the security logs |
| View / Manage Org Locations | See, or change, the location tree |
| View / Manage Committees | See, or change, committees |
| Manage Cities | Add and edit cities |
| Manage People Tags | Add and edit tags |
| Manage Free Form Data | Edit the value lists |
| Manage Deleted People | Review and permanently delete people |
| Manage Duplicate People | Review and delete duplicates |
| Manage Scheduled Jobs | Run and schedule jobs |
