# CSCI 8 - Assignment 4-1: Your Shopping List in a Database

Your Excel shopping list from Assignment 1-4 goes into a database. Then you **read** it
(the table does not change) and **change** it (the table changes). Every arrow carries its
Step number and the SQL that does it; every box says what comes out.

- Answer sheet to download and fill in: **[A4-1-answer-sheet.txt](A4-1-answer-sheet.txt)**
  (open it, then click the **Download raw file** button at the top right).
- Run every Step in [SQLite Fiddle](https://sqlite.org/fiddle/).
- The full instructions are on the Canvas assignment page.

## The whole picture

```
 Assignment 1-4 (Excel)              SQLite Fiddle (database)
┌──────────────────────┐  Step 1    ┌───────────────────────────┐
│ Item   | Price | Qty │ ─────────▶ │ shopping_list   6 rows    │
│ Laptop |  650  |  1  │ CREATE     │ id | item | price | qty   │
│ ...                  │ + INSERT   └─────────────┬─────────────┘
└──────────────────────┘                          │
                                                  │
   READ: the table does not change                │
   ┌──────────────────────────────────────────────┤
   ├─ Step 2  SELECT *                      ─────▶ [ the whole table, 6 rows ]
   ├─ Step 3  price * quantity AS total     ─────▶ [ a Total for every row ]
   ├─ Step 4  SUM(price), SUM(quantity)     ─────▶ [ two sums ]
   ├─ Step 5  SUM / AVG / MAX of total      ─────▶ [ total, average, largest ]
   ├─ Step 6  ORDER BY total DESC           ─────▶ [ the list, largest first ]
   ├─ Step 7  WHERE price > (your number)   ─────▶ [ only the rows you picked ]
   └─ Step 8  COUNT(*)                      ─────▶ [ how many rows ]

   CHANGE: the table itself changes
┌──────────────┐ Step 9  INSERT 10 rows            ┌──────────────────────┐
│ 6 rows       │ ────────────────────────────────▶ │ 16 rows (+10 new)    │
└──────────────┘                                   └──────────┬───────────┘
                 Step 10 UPDATE ... WHERE price < 50          ▼
                         (10% off)                 ┌──────────────────────┐
                                                   │ 16 rows, some on sale│
                                                   └──────────┬───────────┘
                 Step 11 DELETE ... WHERE price < 10          ▼
                                                   ┌──────────────────────┐
                                                   │ 13 rows (-3)         │
                                                   └──────────┬───────────┘
                 Step 12 Download DB                          ▼
                                                   ┌──────────────────────┐
                                                   │ A4-1-shopping.db     │
                                                   └──────────────────────┘
```

## Step by step: the SQL, then what you should see

### Step 1. Make the shopping list table (CHANGE: 0 → 6 rows)

```sql
CREATE TABLE shopping_list (
  id       INTEGER PRIMARY KEY,
  item     TEXT NOT NULL,
  price    REAL NOT NULL,
  quantity INTEGER NOT NULL
);
INSERT INTO shopping_list (item, price, quantity) VALUES
  ('Laptop', 650, 1), ('Mouse', 25, 1), ('Keyboard', 45, 1),
  ('USB drive (64 GB)', 12, 3), ('Headphones', 40, 1), ('Laptop bag', 35, 1);
SELECT * FROM shopping_list;
```
**You should see:** a table of 6 rows, `id` 1 to 6, from Laptop to Laptop bag: your 1-4 list.

### Step 2. Show the whole table (READ)

```sql
SELECT * FROM shopping_list;
```
**You should see:** the same 6 rows as Step 1.

### Step 3. Total = Price x Quantity (READ)

```sql
SELECT item, price, quantity, price * quantity AS total FROM shopping_list;
```
**You should see:** a new `total` column. Laptop's total is 650; USB drive's is 36 (12 x 3).

### Step 4. Add up Price and Quantity (READ)

```sql
SELECT SUM(price), SUM(quantity) FROM shopping_list;
```
**You should see:** one row, two numbers: 807 and 8.

### Step 5. Total, average and largest of Total (READ)

```sql
SELECT SUM(price * quantity), AVG(price * quantity), MAX(price * quantity) FROM shopping_list;
```
**You should see:** one row, three numbers: 831, 138.5 and 650. The same as your 1-4 sheet.

### Step 6. Sort: most expensive first (READ)

```sql
SELECT item, price * quantity AS total FROM shopping_list ORDER BY total DESC;
```
**You should see:** 6 rows, Laptop first and Mouse last.

### Step 7. Pick rows by a condition: YOU choose the price (READ)

```sql
SELECT * FROM shopping_list WHERE price > ___;
```
Replace `___` with a price you choose, for example `40`, then Run.

**You should see:** only the items whose price is more than your number.
With `40` you would get 2 rows. Try a number of your own and check the rows it gives.

### Step 8. Count the items (READ)

```sql
SELECT COUNT(*) FROM shopping_list;
```
**You should see:** one number: 6.

### Step 9. Add 10 items at once (CHANGE: 6 → 16 rows)

```sql
INSERT INTO shopping_list (item, price, quantity) VALUES
  ('Monitor', 150, 1), ('Webcam', 45, 1), ('Desk lamp', 30, 1),
  ('Mouse pad', 10, 2), ('HDMI cable', 8, 2), ('USB hub', 20, 1),
  ('Laptop stand', 28, 1), ('Phone charger', 18, 1),
  ('Microphone', 60, 1), ('Notebook', 3, 5);
SELECT * FROM shopping_list WHERE id > 6;
SELECT COUNT(*) FROM shopping_list;
SELECT SUM(price * quantity), AVG(price * quantity), MAX(price * quantity) FROM shopping_list;
```
**You should see:** three results.
- the 10 new rows, `id` 7 to 16, from Monitor to Notebook;
- the count: 16;
- the Step 5 numbers again, now changed by themselves: total 1233, largest still 650.

### Step 10. Change many items at once: a 10% sale (CHANGE)

```sql
UPDATE shopping_list SET price = price * 0.9 WHERE price < 50;
SELECT * FROM shopping_list;
```
**You should see:** all 16 rows. Every price under 50 is 10% lower (Mouse 25 → 22.5).
Laptop, Monitor and Microphone keep their prices: they are not under 50.

### Step 11. Delete many items at once: items under $10 (CHANGE: 16 → 13 rows)

```sql
DELETE FROM shopping_list WHERE price < 10;
SELECT * FROM shopping_list;
SELECT COUNT(*) FROM shopping_list;
```
**You should see:** 13 rows and the count 13. Three items are gone; after the sale their
prices were under 10.

### Step 12. Save your database

Click **Download DB** in SQLite Fiddle and rename the file `A4-1-shopping.db`.
It holds the 13 rows from Step 11.
