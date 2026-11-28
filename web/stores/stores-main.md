# Stores

The **Stores** module is where you keep track of the goods held in each of your stores: what items you have, how much of each, what came in, what went out, and who approved it. It also lets you raise requisitions with Purchasing and receive the goods that arrive. You will only see the stores and menu items you have been given permission for.

Access is given **store by store**. The same person can, for example, approve issuance forms in one store but only view them in another.

In the sidebar, each store you can access appears as its own folder. Inside it, the screens are grouped into the sections below. A section only appears if you have permission for at least one screen in it.

<!-- screenshot: sidebar showing a store expanded with Stock Items, Data Entry, Purchasing, Reports and Setup -->

---

## Stock Items

A stock item is anything the store keeps, such as a bag of rice, a cable or a bottle of cleaner.

**The stock items list** shows each item's name (with its picture), company, details, category, minimum stock and current stock. Items are grouped under their category. Use **Filter** to narrow the list by:

- Category
- Name
- Stock level: negative stock level, or less than the minimum stock level
- Stock verified: less than 3 months ago, between 3 to 6 months ago, or more than 6 months ago

The **Current Stock** figure is coloured to show how recently someone confirmed it. Hover over it to see the date it was last verified, or a note that it has never been verified.

<!-- screenshot: stock items list with the Current Stock colours and the Actions menu open -->

**Add a stock item**

1. Open **Stock Items** and click **New Stock Item**.
2. Enter the **Name**. Company and Details are optional.
3. Choose the **Category** and the **Measurement Unit**. The units are Quantity, Length (in, ft, cm, m), Weight (gm, kg, lbs) and Volume (liters).
4. Enter the **Current Stock Level** and the **Min Stock Level**.
5. Save.

**Edit a stock item** has five tabs:

| Tab | What it shows |
|-----|---------------|
| General Info | Name, company, details, category, measurement unit, starting stock level, current stock level and minimum stock level |
| Picture | Upload a picture, or take one with the camera |
| Issuance Forms | The issuance forms this item appears in |
| Purchase Forms | The purchase forms this item appears in |
| Adjustments | The stock adjustments made to this item |

**Verify a stock level.** After counting an item on the shelf, click the verify icon in its row. The system asks whether you have verified that the current stock level is the number shown. Confirm, and today's date is recorded as the verification date.

**Delete a stock item.** The delete icon only appears for items that have never been used in a purchase form, issuance form or stock adjustment. You are asked to confirm.

**Actions menu.** Tick one or more rows, then use the gear button:

- **Merge Selected:** combines several entries of the same item into one. Select at least two items. The first selected item is kept and the others are merged into it. This cannot be undone, so you are asked to confirm.
- **Recalculate Selected:** recalculates the current stock level of the selected items from their recorded history.
- **Export Current Stock Levels:** downloads the stock levels as a report.

---

## Data Entry

These three screens record stock moving in and out. They all follow the same pattern: a form is first saved as **unapproved**, and can still be edited. Once someone with approval permission approves it, it becomes read-only and can only be viewed or printed.

### Issuance Forms

An issuance form records items handed out from the store (or returned to it).

**The list** shows the issue date, who it was issued to, the location it is for, and the items with their quantities marked "Issued" or "Returned". Use **Filter** to narrow by status (approved or unapproved), start date, end date and location.

**Create an issuance form**

1. Open **Issuance Forms** and click **New Issuance Form**.
2. Fill in the **Issue Date**, **Issued By / Received By**, **Issued To / Returned By**, **Handed Over To / By**, **For Location** and any **Notes**.
3. Add items one at a time: pick the **Stock Item**, enter the **Quantity**, choose **Issued** or **Returned**, then click **Add Item**. Use the delete icon to remove a line.
4. Save.

An unapproved form has two tabs when you open it: *Issuance Details* and *Attachments*, where you can attach supporting files.

**Actions menu** (tick one or more rows, then the gear button):

- **Approve Selected**
- **Export Selected**
- **Delete Selected** (you are asked to confirm)

In each row, unapproved forms show **Edit** and **Print** icons. Approved forms show **View** and **Print**.

### Purchase Forms

A purchase form records goods bought for the store (or returned to the vendor). It works like an issuance form, with a few differences:

- The fields are **Purchase Date**, **Received By / Returned By**, **Purchased By / Returned To**, **Vendor**, **For Location** and **Notes**.
- Each item line has a **Price**, and is marked **Purchased** or **Returned**.
- The list shows the purchase date, received by, purchased by and the purchase details. Filter by status, start date, end date and vendor.
- Tabs, approval, export, delete and print work the same way as for issuance forms.

### Stock Adjustments

A stock adjustment corrects the recorded quantity of one item, for example after a stock count shows a difference.

**Create a stock adjustment**

1. Open **Stock Adjustments** and click the new button.
2. Choose the **Stock Item**.
3. Choose **Increase by** or **Decrease by**, and enter the **Quantity**.
4. Enter the **Adjustment Date** and **Adjusted By**. An **Adjustment Reason** is optional.
5. Save.

The list shows the stock item, the adjustment ("Increased by" or "Decreased by"), the date and who made it. Filter by status, start date and end date. As with the other forms, you can **Approve Selected**, **Export Selected** and **Delete Selected**. Approved adjustments are view-only.

---

## Purchasing

These screens connect the store with the Purchasing module. The store raises a requisition, Purchasing turns it into an order, and the store receives the goods.

### Requisitions

A requisition is a request to Purchasing for items the store needs.

**The list** shows the number, title, number of items, needed-by date, who raised it and its status. You can search, and filter by status. The statuses are Draft, Submitted, Approved, Rejected, Ordered, Closed and Cancelled.

**Raise a requisition**

1. Open **Requisitions** and click the new button.
2. Enter a **Title** (required), and optionally the **Purpose**, **Needed By** date and **Raised By**.
3. On the *Items* tab, add the items you need and their quantities.
4. Save. The requisition stays a **Draft** and can still be edited.
5. When it is ready, click **Submit**. You are asked to confirm, because it can't be edited after that. If you have unsaved changes, save first.

Other actions depend on the status:

| Status | What you can do |
|--------|-----------------|
| Draft | Edit, Submit, or Delete (with confirmation) |
| Submitted or Approved | Cancel Requisition (with confirmation) |
| Rejected | Read the rejection reason, then **Reopen as Draft** to correct and resubmit |

### Incoming Orders

Orders that Purchasing has placed for your store. The list shows the order, the requisition it came from, the vendor, the order date, the expected date, how much has been received, and the status (Approved, Sent, Partially Received, Received or Closed). Open an order to see what was ordered, what has been received and what is **still due**.

If an order is Approved, Sent or Partially Received, and you may receive goods, you will see a **Receive Goods** option.

### Goods Receipts

A goods receipt records a delivery against an order.

**Receive goods**

1. Open **Incoming Orders**, find the order, and click **Receive Goods**.
2. Enter the **Received On** date (required), **Received By**, the **Delivery Note No.** and any notes.
3. On the *Items Received* tab, for each item enter how many were **Accepted** and how many were **Rejected**, with a remark if needed. You cannot accept more than is still due. Enter a quantity for at least one item.
4. Save.

The accepted quantities are added to the store's stock. Rejected goods are only recorded.

**The receipts list** shows the receipt, order, received-on date, received by, delivery note and status (Posted or Voided).

**Void a receipt.** If a receipt was entered by mistake, open it and click the void button. You must type a reason. The accepted goods are taken back out of the store's stock. The receipt stays in the list marked as Voided, with the date and reason.

---

## Reports

Both reports are shown one month at a time. Use the arrow buttons or the month picker at the top to move between months.

### Issuance Report

A monthly summary of what was issued. For each item it shows the category, the total quantity issued, and the quantity issued to each location.

### Purchase Report

A monthly summary of what was purchased. For each item it shows the category, the total purchased, the quantity by location, the unit price and the total cost. The total spent for the month is shown at the top.

---

## Setup

Setup data is kept separately for each store.

### Vendors

The suppliers you buy from. The list shows name, contact person, contact number and address. Click **New Vendor** to add one (name required; contact person, contact number, address and notes optional). Delete a vendor with the delete icon and confirm.

### Item Categories

The groups your stock items belong to. The list shows each category's name and how many stock items it has. Click **New Item Category** to add one. Delete with the delete icon and confirm.

### Locations

The places in your organization that items are issued to or purchased for. Locations can sit inside other locations. The list shows the name, parent location and description. Click **New Location**, enter a name, optionally a parent location and a description, and save. Delete with the delete icon and confirm.

---

## Administration

### Manage Stores

Only people who manage stores, or their access, see this screen. It lists every store with its name and address.

**Create a store:** click the new-store button (shown only if you may manage stores), enter a name and address, and save.

Opening a store shows these tabs:

- **General Info:** the store's name and address.
- **Permissions:** every store permission, with the users and user groups who hold it. Use the **Add user** or **Add group** icon next to a permission to give it to someone, and remove them from the same row (you are asked to confirm).
- **User Groups:** groups of people for this module. Create a group with a name and description, add users to it, edit it, or delete it. Deleting a group asks for confirmation. You can then give a whole group a permission on the Permissions tab instead of adding people one at a time.

<!-- screenshot: Manage Stores, Permissions tab showing permissions with users and groups -->

---

## Who can use what

There are two kinds of permission. The first is given to the person (or their group) in the main user settings. The second is given per store, on the **Manage Stores > Permissions** tab.

| Permission | Allows |
|-----------|--------|
| Manage Physical Stores | See the Manage Stores screen, create stores and edit their name and address |
| Manage Physical Store Permissions | Open Manage Stores to give or remove store permissions and manage this module's user groups |

Per-store permissions:

| Permission | Allows |
|-----------|--------|
| Manage Setup Data | Vendors, Item Categories and Locations |
| Manage Stock Items | Stock Items screen |
| View / Manage / Approve Issuance Forms | See, create and edit, or approve issuance forms. Any of these also shows the Issuance Report |
| View / Manage / Approve Purchase Forms | See, create and edit, or approve purchase forms. Any of these also shows the Purchase Report |
| View / Manage / Approve Stock Adjustments | See, create and edit, or approve stock adjustments |
| View / Manage Requisitions | See requisitions, or raise, submit, reopen, cancel and delete them |
| View Goods Receipts | See incoming orders and goods receipts |
| Receive Goods | Receive goods against an order and void receipts |

Stock Items also appears for anyone who can work with issuance forms, purchase forms or stock adjustments, because they need to pick items.
