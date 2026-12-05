The Relationships window shows how your tables are linked, lets you create relationships, and enforces referential integrity so that related data stays consistent.

![Relationships window](https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/relationships.png)

## Open the window

Click **Relationships** on the **Database Tools** tab. The **Relationship Design** tab appears. If your database has relationships, the window shows the tables involved.

- Drag a table by its title bar to move it, or select it and use the arrow keys.
- Click **Add Tables** to show other tables. Select a table and click **Hide Table** (or press Delete) to remove it from the window. This does not delete the table or its relationships.
- With a table selected, **Direct Relationships** shows the tables related to it. **All Relationships** shows every relationship.
- **Clear Layout** empties the window. The relationships are not deleted.
- **Relationship Report** produces a printable report of the layout.
- **Close** closes the window.

The window also lists all relationships in a **Relationships list** with buttons to edit or delete each one. The layout is saved with the database.

## Create a relationship

A relationship links a field of a parent table (usually its primary key) to a field of a child table (the foreign key). For example, `Customers.CustomerID` is linked to `Orders.CustomerID`.

To create a relationship:

1. Add both tables to the window.
2. Drag the field of one table onto the matching field of the other table. The **Edit Relationships** dialog opens, with the table that has the unique side as the parent. You can also click **Edit Relationships** on the **Relationship Design** tab.
3. Check the **Table/Query** (parent) and **Related Table/Query** (child) fields. Add pairs of fields for a composite key.
4. Tick **Enforce Referential Integrity** if you want it (see below).
5. Choose the **Join Type**.
6. Click **Create**.

> **Note:** The fields of a relationship must have the same data type and size, and the parent field needs a unique index (usually the primary key). A relationship joins two different tables.

To change a relationship, double-click its line, or select it and click **Edit Relationships**. To delete it, use the delete button in the list and confirm.

## Referential integrity

When **Enforce Referential Integrity** is on:

- You cannot add a record to the child table whose key has no matching record in the parent table. BaseCraft says "No matching record exists in the related table".
- You cannot delete a parent record that has related records, or change its key, unless a cascade option is on.
- You cannot turn it on if existing records already break it. BaseCraft tells you how many.

Two options go with it:

| Option | Effect |
|---|---|
| **Cascade Update Related Fields** | When the key of a parent record changes, the related fields change with it |
| **Cascade Delete Related Records** | When a parent record is deleted, its related records are deleted too. BaseCraft shows the number of records at stake before you confirm |

> **Note:** Cascade deletes can remove many records at once and cannot be undone. Use them with care.

## Join types

The **Join Type** is the default join used when you add both tables to a query:

1. Only include rows where the joined fields from both tables are equal (inner join).
2. Include ALL records from the parent table and only those records from the child table where the joined fields are equal.
3. Include ALL records from the child table and only those records from the parent table where the joined fields are equal.

You can change the join in each query (see [Queries](Queries)).

## Relationships and design changes

A field that is part of a relationship cannot be renamed, deleted or have its type, size or index changed. Delete the relationship first, or change the field in the relationship dialog. If a relationship is changed outside BaseCraft (for example by another tool), BaseCraft adapts and tells you which relationships were updated, removed, or kept without referential integrity.

See also: [Tables](Tables), [Datasheet](Datasheet), [Queries](Queries), [Forms](Forms)
