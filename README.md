# CSCI 8 - Assignment 3-1: Your Shopping List in a Database

Your Excel shopping list from Assignment 1-4 goes into a database. Then you **read** it
(the table does not change) and **change** it (the table changes). Every arrow carries its
Step number and the SQL that does it; every box is the result you should see.

- Answer sheet to download and fill in: **[A3-1-answer-sheet.txt](A3-1-answer-sheet.txt)**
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
   ├─ Step 2  SELECT *                      ─────▶ [ the whole table ]
   ├─ Step 3  price * quantity AS total     ─────▶ [ Total per row ]
   ├─ Step 4  SUM(price), SUM(quantity)     ─────▶ [ 807 | 8 ]
   ├─ Step 5  SUM / AVG / MAX of total      ─────▶ [ 831 | 138.5 | 650 ]
   ├─ Step 6  ORDER BY total DESC           ─────▶ [ sorted, largest first ]
   ├─ Step 7  WHERE price > 40              ─────▶ [ Laptop, Keyboard ]
   └─ Step 8  COUNT(*)                      ─────▶ [ 6 ]

   CHANGE: the table itself changes
┌──────────────┐ Step 9  INSERT 10 rows            ┌──────────────────────┐
│ 6 rows       │ ────────────────────────────────▶ │ 16 rows (+10 new)    │
└──────────────┘                                   └──────────┬───────────┘
                 Step 10 UPDATE ... WHERE price < 50          ▼
                         (10% off)                 ┌──────────────────────┐
                                                   │ 16 rows, 13 on sale  │
                                                   └──────────┬───────────┘
                 Step 11 DELETE ... WHERE price < 10          ▼
                                                   ┌──────────────────────┐
                                                   │ 13 rows (-3)         │
                                                   └──────────┬───────────┘
                 Step 12 Download DB                          ▼
                                                   ┌──────────────────────┐
                                                   │ A3-1-shopping.db     │
                                                   └──────────────────────┘
```

## Step by step: the SQL, then the result you should see

Your table may look a little different when you paste it (spaces, line breaks). That is fine.
The **values** must match.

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
```
                    ▼
╭────┬───────────────────┬───────┬──────────╮
│ id │       item        │ price │ quantity │
╞════╪═══════════════════╪═══════╪══════════╡
│  1 │ Laptop            │ 650.0 │        1 │
│  2 │ Mouse             │  25.0 │        1 │
│  3 │ Keyboard          │  45.0 │        1 │
│  4 │ USB drive (64 GB) │  12.0 │        3 │
│  5 │ Headphones        │  40.0 │        1 │
│  6 │ Laptop bag        │  35.0 │        1 │
╰────┴───────────────────┴───────┴──────────╯
```

### Step 2. Show the whole table (READ)

```sql
SELECT * FROM shopping_list;
```
```
                    ▼
the same 6 rows as Step 1
```

### Step 3. Total = Price x Quantity (READ)

```sql
SELECT item, price, quantity, price * quantity AS total FROM shopping_list;
```
```
                    ▼
╭───────────────────┬───────┬──────────┬───────╮
│       item        │ price │ quantity │ total │
╞═══════════════════╪═══════╪══════════╪═══════╡
│ Laptop            │ 650.0 │        1 │ 650.0 │
│ Mouse             │  25.0 │        1 │  25.0 │
│ Keyboard          │  45.0 │        1 │  45.0 │
│ USB drive (64 GB) │  12.0 │        3 │  36.0 │
│ Headphones        │  40.0 │        1 │  40.0 │
│ Laptop bag        │  35.0 │        1 │  35.0 │
╰───────────────────┴───────┴──────────┴───────╯
```

### Step 4. Add up Price and Quantity (READ)

```sql
SELECT SUM(price), SUM(quantity) FROM shopping_list;
```
```
                    ▼
╭────────────┬───────────────╮
│ SUM(price) │ SUM(quantity) │
╞════════════╪═══════════════╡
│      807.0 │             8 │
╰────────────┴───────────────╯
```

### Step 5. Total, average and largest of Total (READ)

```sql
SELECT SUM(price * quantity), AVG(price * quantity), MAX(price * quantity) FROM shopping_list;
```
```
                    ▼
╭───────────────────────┬───────────────────────┬───────────────────────╮
│ SUM(price * quantity) │ AVG(price * quantity) │ MAX(price * quantity) │
╞═══════════════════════╪═══════════════════════╪═══════════════════════╡
│                 831.0 │                 138.5 │                 650.0 │
╰───────────────────────┴───────────────────────┴───────────────────────╯
```

### Step 6. Sort: most expensive first (READ)

```sql
SELECT item, price * quantity AS total FROM shopping_list ORDER BY total DESC;
```
```
                    ▼
╭───────────────────┬───────╮
│       item        │ total │
╞═══════════════════╪═══════╡
│ Laptop            │ 650.0 │
│ Keyboard          │  45.0 │
│ Headphones        │  40.0 │
│ USB drive (64 GB) │  36.0 │
│ Laptop bag        │  35.0 │
│ Mouse             │  25.0 │
╰───────────────────┴───────╯
```

### Step 7. Pick rows by a condition: items over $40 (READ)

```sql
SELECT * FROM shopping_list WHERE price > 40;
```
```
                    ▼
╭────┬──────────┬───────┬──────────╮
│ id │   item   │ price │ quantity │
╞════╪══════════╪═══════╪══════════╡
│  1 │ Laptop   │ 650.0 │        1 │
│  3 │ Keyboard │  45.0 │        1 │
╰────┴──────────┴───────┴──────────╯
```

### Step 8. Count the items (READ)

```sql
SELECT COUNT(*) FROM shopping_list;
```
```
                    ▼
╭──────────╮
│ COUNT(*) │
╞══════════╡
│        6 │
╰──────────╯
```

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
```
                    ▼  the 10 new rows
╭────┬───────────────┬───────┬──────────╮
│ id │     item      │ price │ quantity │
╞════╪═══════════════╪═══════╪══════════╡
│  7 │ Monitor       │ 150.0 │        1 │
│  8 │ Webcam        │  45.0 │        1 │
│  9 │ Desk lamp     │  30.0 │        1 │
│ 10 │ Mouse pad     │  10.0 │        2 │
│ 11 │ HDMI cable    │   8.0 │        2 │
│ 12 │ USB hub       │  20.0 │        1 │
│ 13 │ Laptop stand  │  28.0 │        1 │
│ 14 │ Phone charger │  18.0 │        1 │
│ 15 │ Microphone    │  60.0 │        1 │
│ 16 │ Notebook      │   3.0 │        5 │
╰────┴───────────────┴───────┴──────────╯
                    ▼  rows now
╭──────────╮
│ COUNT(*) │
╞══════════╡
│       16 │
╰──────────╯
                    ▼  the Step 5 numbers changed by themselves
╭───────────────────────┬───────────────────────┬───────────────────────╮
│ SUM(price * quantity) │ AVG(price * quantity) │ MAX(price * quantity) │
╞═══════════════════════╪═══════════════════════╪═══════════════════════╡
│                1233.0 │               77.0625 │                 650.0 │
╰───────────────────────┴───────────────────────┴───────────────────────╯
```

### Step 10. Change many items at once: a 10% sale (CHANGE: 13 prices)

```sql
UPDATE shopping_list SET price = price * 0.9 WHERE price < 50;
SELECT * FROM shopping_list;
```
```
                    ▼  every price under 50 is now 10% lower
╭────┬───────────────────┬───────┬──────────╮
│ id │       item        │ price │ quantity │
╞════╪═══════════════════╪═══════╪══════════╡
│  1 │ Laptop            │ 650.0 │        1 │   unchanged
│  2 │ Mouse             │  22.5 │        1 │   25 → 22.5
│  3 │ Keyboard          │  40.5 │        1 │   45 → 40.5
│  4 │ USB drive (64 GB) │  10.8 │        3 │   12 → 10.8
│  5 │ Headphones        │  36.0 │        1 │   40 → 36
│  6 │ Laptop bag        │  31.5 │        1 │   35 → 31.5
│  7 │ Monitor           │ 150.0 │        1 │   unchanged
│  8 │ Webcam            │  40.5 │        1 │   45 → 40.5
│  9 │ Desk lamp         │  27.0 │        1 │   30 → 27
│ 10 │ Mouse pad         │   9.0 │        2 │   10 → 9
│ 11 │ HDMI cable        │   7.2 │        2 │    8 → 7.2
│ 12 │ USB hub           │  18.0 │        1 │   20 → 18
│ 13 │ Laptop stand      │  25.2 │        1 │   28 → 25.2
│ 14 │ Phone charger     │  16.2 │        1 │   18 → 16.2
│ 15 │ Microphone        │  60.0 │        1 │   unchanged
│ 16 │ Notebook          │   2.7 │        5 │    3 → 2.7
╰────┴───────────────────┴───────┴──────────╯
```

### Step 11. Delete many items at once: items under $10 (CHANGE: 16 → 13 rows)

```sql
DELETE FROM shopping_list WHERE price < 10;
SELECT * FROM shopping_list;
SELECT COUNT(*) FROM shopping_list;
```
```
                    ▼  Mouse pad (9.0), HDMI cable (7.2) and Notebook (2.7) are gone
╭────┬───────────────────┬───────┬──────────╮
│ id │       item        │ price │ quantity │
╞════╪═══════════════════╪═══════╪══════════╡
│  1 │ Laptop            │ 650.0 │        1 │
│  2 │ Mouse             │  22.5 │        1 │
│  3 │ Keyboard          │  40.5 │        1 │
│  4 │ USB drive (64 GB) │  10.8 │        3 │
│  5 │ Headphones        │  36.0 │        1 │
│  6 │ Laptop bag        │  31.5 │        1 │
│  7 │ Monitor           │ 150.0 │        1 │
│  8 │ Webcam            │  40.5 │        1 │
│  9 │ Desk lamp         │  27.0 │        1 │
│ 12 │ USB hub           │  18.0 │        1 │
│ 13 │ Laptop stand      │  25.2 │        1 │
│ 14 │ Phone charger     │  16.2 │        1 │
│ 15 │ Microphone        │  60.0 │        1 │
╰────┴───────────────────┴───────┴──────────╯
                    ▼
╭──────────╮
│ COUNT(*) │
╞══════════╡
│       13 │
╰──────────╯
```

### Step 12. Save your database

Click **Download DB** in SQLite Fiddle and rename the file `A3-1-shopping.db`.
It holds the 13 rows above.
