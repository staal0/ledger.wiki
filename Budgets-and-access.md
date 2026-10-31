## Several budgets

Ledger can hold several budgets, for example one for the household and one per person. Each has its own years and lines. An admin creates them under [[Administration]].

When you can see more than one budget, a menu next to the year switches between them. In [[Settings]] you choose the **start budget**, the one opened from the menu.

## Who sees a budget

A budget is visible to:

- **its owner**
- **chosen members**
- **groups** from your identity provider
- **everyone**, if it is marked so

Admins see every budget. The default budget, the first one, starts out shared with everyone.

## Roles

Roles come from the groups your identity provider sends at login; the [README](https://github.com/staal0/ledger#roles) explains how they are set up.

| Role | Can |
|---|---|
| Viewer | read budgets and statistics, and export |
| Editor | also change budgets, create years, and import bank transactions |
| Admin | also use the Manage page |

## Linked lines

A line can take its amounts from a line in another budget. For example, the joint budget's "Transfer from Alex" can follow Alex's own "Transfer to joint account".

- **Making a link:** press **🔗** on the line and choose the line it follows.
- **Following along:** a linked line's amounts cannot be typed in. They follow the other line, also when it changes later.
- **Managing links:** admins see every link under [[Administration]] and can undo it there.
