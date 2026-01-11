# Tables and Data Manipulation

## Creating a Table

A table is the repository of data (like a spreadsheet in a folder).

```sql
CREATE TABLE ingredients (
  id INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  title VARCHAR ( 255 ) UNIQUE NOT NULL
);
```

### Key Concepts

- **Data Types**: `INTEGER` (or `INT`, `INT4`), `VARCHAR(n)` (string with max length `n`).
- **Identity**: `GENERATED ALWAYS AS IDENTITY` is the modern SQL-compliant way to create auto-incrementing IDs (prefer over `SERIAL`).
- **Constraints**: `UNIQUE`, `NOT NULL`.

## Basic record operations

### Insert Data

```sql
INSERT INTO ingredients (title) VALUES ('bell pepper');
```

_Note: ID is handled automatically._

### Query Data

```sql
SELECT * FROM ingredients;
```

### Delete Table

```sql
DROP TABLE ingredients;
```

_Warning: This action is irreversible._

## Altering Tables

### Add Column(s)

```sql
-- Single column
ALTER TABLE ingredients ADD COLUMN image VARCHAR ( 255 );

-- Multiple columns with DEFAULT
ALTER TABLE ingredients
ADD COLUMN image VARCHAR ( 255 ),
ADD COLUMN type VARCHAR ( 50 ) NOT NULL DEFAULT 'vegetable';
```

### Drop Column

```sql
ALTER TABLE ingredients DROP COLUMN image;
```
