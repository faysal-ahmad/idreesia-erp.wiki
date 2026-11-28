# Purchasing

The **Purchasing** module helps you ask for something, get it approved, order it, check what arrived, record the vendor's bill and pay it, with a record of who did what. It also handles small cash purchases through petty cash. You will only see the menu items and buttons your permissions allow. If something is missing, ask your administrator.

## The flow at a glance

```
Requisition → (Quotes) → Purchase Order → Goods Receipt → Invoice → Payment
```

1. **Requisition:** someone asks for items. An approver approves or rejects it.
2. **Quote** (optional): record vendors' price offers and pick one.
3. **Purchase Order:** the formal order to a vendor. It is approved, then sent.
4. **Goods Receipt:** record what actually arrived. Partial deliveries are fine.
5. **Invoice:** record the vendor's bill.
6. **Payment:** pay one or more of a vendor's invoices.

Everything starts with a requisition: a purchase order can only be made from a requisition or from a quote for one. Each document gets a number automatically (for example `PR-2026-0001` for a requisition and `PO-2026-0001` for an order). Numbers start again each year.

Small cash purchases skip this flow and use petty cash instead (see **Petty Cash** below).

**Working with documents**

- Lists show every document with a status tag. Click **Filter** to narrow by number, status, vendor and dates, then **Search**. Active filters show as tags above the table; click the x on a tag to remove it. Click a row to open it.
- A document page shows the details, the items, and tabs for attachments and history. The buttons at the top are the actions you can take right now.
- Only a **draft** can be edited. Once a document moves on, its details are locked.
- If someone else changes a document while you edit it, your save is refused. Reload the page and make your change again.

<!-- screenshot: Purchasing sidebar showing the menu and groups -->

The sidebar lists **Dashboard, Requisitions, Quotes, Purchase Orders, Goods Receipts, Invoices, Payments**, followed by the groups **Petty Cash**, **Reports**, **Setup** and **Administration**.

---

## Dashboard

Counters at a glance: requisitions awaiting approval, orders awaiting approval, open orders, overdue invoices, total payable and the overdue amount.

<!-- screenshot: Purchasing dashboard -->

---

## Requisitions

A requisition is an internal request: what you need, why, and by when.

**Create a requisition**

1. Open **Requisitions** and click the new button.
2. Enter a title, the purpose, who it is for and the date it is needed by.
3. Add the items and estimated prices (see *Adding items* below).
4. Save. It is a **Draft**; nothing happens until you submit it.

**Moving it along**

| Button | Who | What it does |
|---|---|---|
| Submit for Approval | Requester | Sends it to the approvers. It is locked from now on. |
| Approve | Approver | Approves it. |
| Reject | Approver | Rejects it. You are asked for a reason. |
| Reopen as Draft | Requester | Turns a rejected requisition back into a draft so you can fix it and submit again. |
| Add Quote | Order staff | Records a vendor's quote against an approved requisition. |
| Create Purchase Order | Order staff | Pick a vendor; an order is created with the requisition's items copied in. |
| Cancel Requisition | Requester | Cancels it. |
| Delete | Requester | Removes a draft completely. |

Once an order has been made from a requisition it shows as **Ordered**. When every order made from it has been received (or closed) it becomes **Closed** by itself. If a receipt is voided, or another order is made from it, it goes back to Ordered. If the rest will never be bought, an order person can click **Close Requisition**.

**Requisitions from stores.** A store can raise a requisition for its own stock items from the store's own screens. These appear in the Requisitions list with the store's name in the **Source** column. Purchasing approves or rejects them and makes the order. Only the store can edit, submit or delete its own draft, and the **store** (not Purchasing) records the goods when they arrive.

<!-- screenshot: Requisitions list with status tags and Source column -->

---

## Quotes

A quote records a price offer from a vendor. Quotes are optional but handy for comparing vendors.

1. Open an approved requisition and click **Add Quote**. A quote is always for a requisition.
2. Choose the vendor, enter the quote date, how long it is valid and the vendor's reference. Give each listed item its price (and a smaller quantity if the vendor offers less). You can drop items the vendor didn't quote. Attach the vendor's document if you have it.
3. Add one quote per vendor.

On a quote page, **Select This Quote** picks the winner; the other open quotes for the same requisition are rejected automatically. **Reject** turns one down. From the selected quote, **Create Purchase Order** creates an order with that vendor's prices.

---

## Purchase Orders

Create an order from a requisition (**Create Purchase Order**) or from a quote. In the draft, enter the order date, expected delivery date, delivery address and payment terms, give each item its price and tax, and optionally a discount and shipping. You can't add or remove items; a quantity can only go down, never above what was requested. The total is calculated for you.

| Button | What it does |
|---|---|
| Submit for Approval | Sends the draft to an approver. |
| Approve | Approves the order. Its items are now locked. |
| Return to Draft | An approver sends it back to the creator, with a reason, for changes. |
| Mark as Sent | Records that the order has been sent to the vendor. |
| Receive Goods | Opens a new goods receipt for this order. |
| Record Invoice | Opens a new invoice for this order. |
| Print | Opens a printable copy to give or send to the vendor. |
| Close Order | Finishes a received order, even if not everything arrived. |
| Cancel Order | Cancels it. Not possible once goods or invoices are recorded; void those first. |
| Delete | Removes a draft. |

**Statuses:** Draft, Pending Approval, Approved, Sent, Partially Received, Received, Closed (or Cancelled). Receiving goods moves the status along on its own.

To change an approved order, cancel it and make a new one from the requisition. Orders for a store are received by the store, so **Receive Goods** isn't offered on them.

---

## Goods Receipts

Record a goods receipt every time a delivery arrives.

1. On the purchase order, click **Receive Goods** (or use **Goods Receipts** and choose the order).
2. Enter the received date, who received it and the vendor's delivery note number.
3. For each item, enter how many you are **Receiving Now**. The page shows what was ordered and what has been received so far. Enter damaged or refused quantities under **Rejected**, and add remarks if needed.
4. Save. The receipt is posted and the order updates.

- You cannot receive more than was ordered.
- Make one receipt per delivery; the order becomes **Partially Received**, then **Received**.
- To fix a mistake, open the receipt and click **Void Receipt**. The quantities go back onto the order. This is not allowed if an invoice already bills those items.

---

## Invoices

Record the bill you get from a vendor.

1. On the purchase order click **Record Invoice**, or use **Invoices** and add a new one.
2. Enter the vendor's **invoice number** exactly as printed, the invoice date and due date. Choose the order (or several orders, if one invoice covers more than one). Each order's items are filled in with what has been received and not yet invoiced.
3. Save. The invoice starts as **Unpaid**.

- A vendor's invoice number can be entered only once per vendor, which catches duplicates.
- An invoice can bill only what has been received and not yet invoiced. If the vendor billed for more, you get a warning titled "Billed for more than was received". You can still save if you confirm; the invoice is then marked **Disputed**.
- **Mark as Disputed** / **Clear Dispute** flags an invoice you are querying with the vendor. The invoice stays payable.
- **Edit Invoice Details** changes an unpaid invoice.
- **Void Invoice** cancels a wrong invoice (not possible if payments are recorded against it; void those first).
- **New Payment** appears on unpaid and part-paid invoices.

**Statuses:** Unpaid, Partially Paid, Paid, Voided.

---

## Payments

A payment records money paid to one vendor, covering one or more of their invoices.

1. Click **New Payment** on an invoice, or open **Payments** and add a new one, choosing the vendor.
2. Enter the payment date, the method (**cash**, **bank transfer** or **cheque**) and a reference such as the cheque or transfer number.
3. The page lists the vendor's invoices that still have a balance ("Invoices to Pay"). In **Pay Now**, enter how much of each you are paying.
4. Save.

- You cannot pay more than an invoice's remaining balance.
- Invoices change to **Partially Paid** or **Paid** automatically.
- Advance payments (before there is an invoice) are not supported.
- To fix a mistake, open the payment and click **Void Payment**. The amounts become owed again.

---

## Petty Cash

Small cash purchases do not need a requisition, order or receipt.

### Petty Cash Vouchers

Every purchase from a fund is recorded on a voucher.

1. Click **New Voucher**. Choose the fund, the expense head, the date, who was paid and the purpose. All items on a voucher go to the same expense head.
2. Add a line for each item: what it is, the quantity and the price.
3. If an item should go into a store's stock, tick **Add to a store's stock** on that line and choose the store and the item.
4. Save, then open the **Receipts** tab and attach a photo or scan of the receipt.
5. Click **Submit for Approval**.

An approver clicks **Approve**, which pays the voucher out: the cash is taken from the fund and any stock lines are added to their stores. A rejected voucher comes back with the reason; fix it and submit again. An approved voucher can be **voided** until it is part of a replenishment; the cash goes back into the fund and the stock is taken back out (not possible if the goods were already issued from the store).

### Petty Cash Replenishments

When a fund runs low, click **Request Replenishment**. Choose the fund and the approved vouchers to include (all are ticked to start), and optionally enter the cash you counted. The page shows the difference from what the books expected. Once approved, the amount goes back into the fund. If rejected, the vouchers are freed for another request.

### Petty Cash Ledger

Choose a fund and a date range to see its cash book, with **Dr**, **Cr** and **Balance** columns and a column for each expense head.

<!-- screenshot: Petty Cash Ledger -->

Petty cash spending has its own lists and does not appear under purchase orders.

---

## Reports

Needs the reports permission. The **Reports** group has five screens: **Spending by Vendor**, **Spending by Month**, **Open Orders**, **Payables Aging** and **Vendor Ledger**. Each can be filtered (vendor, dates) and downloaded to Excel.

| Report | Answers |
|---|---|
| Spending by Vendor | How much each vendor has billed, been paid, and what is outstanding. |
| Spending by Month | Total billed each month. |
| Open Orders | Orders still waiting for goods, how much is due, and whether delivery is late (**Overdue only** shows just the late ones). |
| Payables Aging | What you owe each vendor: Not Yet Due, 1-30, 31-60 and 61+ days overdue. |
| Vendor Ledger | One vendor's invoices and payments in date order with a running balance. |

---

## Setup

### Vendors

The businesses you buy from. Click the new button, fill in at least the name, and save. You can also store a contact person, phone, email, address, tax number, payment terms (days until an invoice is due), bank details and notes. Payment terms are used to work out invoice due dates.

To stop using a vendor, mark it **inactive**: it can't be picked on new documents but stays on old ones. A vendor used on any document can't be deleted.

### Petty Cash Funds

A fund is a cash float held by one person, the custodian. Click **New Fund** and enter the name, the custodian, the float, and optionally the largest amount allowed on one voucher. The fund starts out holding the whole float.

### Petty Cash Expense Heads

An expense head says what money was spent on (for example "Refreshments"). Click **New Expense Head** and enter a name and optional description. A head can be deactivated so it is no longer offered on new vouchers, and deleted only if no voucher uses it.

### Catalog

An optional list of things you buy often, which keeps names and units consistent. Each item has a name, unit, optional category, optional **Company** and optional default price. After an order is approved, the catalog remembers the **last price** and **last vendor**. Names must be unique. An item used on documents can be made inactive but not deleted.

To add a picture, open the item and use **Upload Picture** (file), **Take Picture** (camera) or **Remove Picture**. It saves straight away.

<!-- screenshot: Catalog item with picture section -->

### Adding items on a document

Requisitions, quotes, orders and invoices share the same item table.

1. Click to add a line.
2. Pick a catalog item or just type what you want. Free text is always allowed.
3. Picking a catalog item fills in the unit and last or default price; you can change them.
4. Enter the quantity (and the price, if the document has one). Totals update as you type.
5. Click **Add to catalog** on a typed line to save it for next time.

A document can have up to 200 lines.

---

## Administration

### Attachments and History

Most documents have an **Attachments** tab for the vendor's quote, delivery note, invoice scan or payment slip (PDF, images, Office documents and text files, up to 10 MB each). The **History** tab lists every change: who, when and what (needs the audit log permission).

### Audit Logs

Lists every change across all documents, newest first. Filter by document type or date range, and click a document name to open it.

### Permissions

Shown to people with the manage-permissions permission. The **Permissions** tab lists every Purchasing permission with the people and groups who hold it. Use the add-user icon to give a permission to a karkun who has a user account (search by name, CNIC or phone), the group icon to give it to a Purchasing user group, and the x on a tag to remove it.

The **User Groups** tab keeps Purchasing people organised (for example "Buyers" and "Approvers"). Use **New Group** to create one, and add or remove members. Anyone in a group has all the group's permissions. A group that still has members can't be deleted.

The system does **not** stop someone with approve permission from approving a document they created. If you want separation, give create and approve permissions to different people.

---

## Who can use what

| Permission | Allows |
|---|---|
| View / Manage Vendors | See / add, edit and deactivate vendors |
| Manage Catalog | Add, edit and deactivate catalog items |
| View / Manage / Approve Requisitions | See / create, edit, submit and cancel / approve and reject |
| View / Manage / Approve Orders | See / create and edit orders and quotes, send, cancel and close / approve and return to draft |
| View / Manage Receipts | See / record and void goods receipts |
| View / Manage Invoices | See / enter, edit, dispute and void invoices |
| View / Manage Payments | See / record and void payments |
| View Petty Cash | See funds, vouchers and replenishments |
| Manage Petty Cash Funds | Create, edit and deactivate funds and expense heads |
| Manage Petty Cash Vouchers | Create, edit, submit and delete vouchers; request replenishments |
| Approve Petty Cash Vouchers | Approve, reject and void vouchers |
| Approve Petty Cash Replenishments | Approve and reject replenishment requests |
| View Reports | Dashboard figures, reports and Excel downloads |
| View Audit Logs | The Audit Logs page and the History tab |
| Manage Purchasing Permissions | The Permissions page |
