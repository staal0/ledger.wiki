The CSV import brings your bank's transactions into Ledger. You can then:

- **Assign them:** put each transaction on a budget line, by hand or by rules.
- **Compare:** see what you spent next to what you budgeted.
- **Fill in the budget:** write what actually happened into the budget.

It is a plugin, so an admin first turns it on under **Manage → Plugins**.

![Turning the CSV import on](images/manage-plugins.png)

The page has four tabs: **Import**, **Transactions**, **Rules** and **Budget vs. actual**.

## Import

![The Import tab](images/bank-import.png)

1. **Add an account,** e.g. *Budget account*. Every budget has its own accounts.
2. **Choose the account and your bank's CSV export,** and press **Read file**.
3. **Check the preview:** every row is shown as **New** or **Imported before**. Nothing is saved yet.
4. **Press Import** to add the new rows.

![Checking the file before importing](images/bank-preview.png)

**Good to know:**

- **Rows imported before are skipped,** so you can import overlapping exports, e.g. every month the last 90 days. Two real purchases that are exactly alike, on the same day with the same text and amount, are both kept.
- **The file itself is never stored,** only its transactions.
- **Undo:** an import can be undone in the list of imports. Single transactions can also be deleted on the Transactions tab, but a deleted row comes back if a file with it is imported again.

## Transactions

The Transactions tab lists a year's transactions. By default it shows only those not yet assigned, so the list is your to-do list.

![Assigning transactions to budget lines](images/bank-transactions.png)

- **Assigning:** pick a **budget line** of that year for each transaction, or **Ignore** for what should not count, such as transfers between your own accounts.
- **Remember:** with **Remember** ticked (the default), saving makes a [rule](#rules) from the transaction's text. The rule then assigns the matching transactions straight away, including future imports.
- **Marking:** transactions assigned by a rule are marked *by rule*. Changing one by hand makes it yours, and rules leave it alone from then on.
- **Long lists:** these are split into pages; choose 25, 50, 100 or 200 per page.

## Rules

A rule assigns every transaction whose text contains the rule's text to a budget line, or ignores it.

![The Rules tab](images/bank-rules.png)

- **Matching:** capital letters do not matter.
- **`*` stands for any text:** `pharmacy*street` matches "Pharmacy Main Street 12" but not "Pharmacy Station".
- **Most specific wins:** when several rules fit, the one with the most text wins.
- **Hand-made choices are kept:** rules only assign transactions that are not assigned. Those you assigned by hand are left alone.
- **Changes follow:** changing or deleting a rule also changes what it assigned.

**Tip:** shorten a learned rule to the part that stays the same. In the picture, the mortgage rule is just the loan number `4400112233`, so it matches however the bank words the text.

## Budget vs. actual

This tab shows each budget line's budgeted and actual amount, with the difference.

![Budget vs. actual](images/bank-compare.png)

- **Actual:** the sum of the transactions assigned to the line. Money out counts as spent on expense and allocation lines, money in counts as income. Ignored transactions are left out.
- **Difference:** green where the line did better than budgeted (spent less, or earned more), red where it did worse.
- **Period:** by default only the **imported months** are compared, so a month without transactions does not look as if nothing was spent. You can also choose the year to date, the whole year or one month.
- **Unassigned transactions** in the period are counted at the top, with a link to assign them.

## Fill the budget from the bank

**Fill the budget from the bank…** writes the actual amounts into the budget. It is useful to turn last year's bank data into a budget, or to follow a year as it happens.

![Filling the budget from the bank](images/bank-fill.png)

- **Preview first:** the preview lists every amount that would change, now and new. Nothing changes until you press **Fill**.
- **Fill empty amounts** (the default) fills only empty amounts, and keeps amounts you set yourself.
- **Overwrite amounts** replaces those too.
- **Left alone:** only imported months are filled. Lines without transactions in a month, and linked lines, are not changed.
- **History:** each amount is saved like an edit on the budget page, so it can be restored under [[Administration]].
- **A month in parts:** import the first half, fill, and later import the rest and fill again. The amount follows along, as long as you have not changed it by hand in between.

## Bank formats

The import reads the common `date;text;amount;currency` layout with a decimal comma, in UTF-8 or Windows-1252. More bank layouts can be added in the plugin's code.
