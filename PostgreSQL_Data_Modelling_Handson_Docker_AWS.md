# PostgreSQL Data Modelling Hands-On Guide: Docker + AWS (Windows PowerShell)

**Goal:** Learn why database design matters more than tuning. You will start PostgreSQL in Docker, validate your setup with basic SQL, load a poorly designed 500,000-row table, measure its speed and storage size, redesign it into a clean normalized schema, measure again, and then optionally deploy the same database to AWS RDS.

**Core Principle:** *PostgreSQL performance starts with data modelling, not tuning.*

- **Audience:** Beginners (every PowerShell, Docker, `psql`, and SQL command is explained step by step)
- **Estimated Time:** ~3 hours (Introduction & Setup: 15 min | Data Modelling Lab: ~140 min + 15 min break | AWS RDS & Wrap-up: 25 min)
- **Environment:** **Windows PowerShell** on Windows 10/11 + Docker Desktop

---

## 0. Key Terms (Plain-English Glossary)

| Term | What It Means |
|---|---|
| **Relational Database** | Software that stores structured data in tables (rows and columns) linked by keys so business facts stay accurate. |
| **PostgreSQL** | A widely used, open-source relational database known for reliability, strict data integrity, and rich SQL features. |
| **Docker** | A tool that runs software inside an isolated box called a *container*, so you do not have to install PostgreSQL directly on Windows. |
| **Image** | A read-only template (for example `postgres:16`). You create running containers from an image. |
| **Container** | A running instance of an image. If you delete a container without a volume, its data is lost. |
| **Volume** | Storage managed by Docker outside the container so your database survives container restarts or deletion. |
| **Port Mapping (`5432:5432`)** | Connects port `5432` on your Windows machine to port `5432` inside the container (PostgreSQL's default port). |
| **`psql`** | PostgreSQL's built-in command-line client for running SQL queries and inspecting tables. |
| **Schema Design** | How you organize data into tables, columns, data types, constraints, and relationships. |
| **Primary Key (PK)** | A column (or set of columns) that uniquely identifies every row in a table (for example `customer_id`). |
| **Foreign Key (FK)** | A column in one table that references a Primary Key in another table, guaranteeing valid links. |
| **Normalization (3NF)** | Storing each fact in one place (its own table) and linking tables with keys to avoid duplicates and update errors. |
| **Index** | A sorted lookup structure (like a book's index) that lets PostgreSQL find matching rows without scanning the entire table. |
| **`EXPLAIN ANALYZE`** | Actually runs your query and prints the execution plan, scan type, row counts, and exact timing. |
| **AWS CLI / IAM / RDS** | AWS's command-line tool (`aws`), identity/permissions service (IAM), and managed PostgreSQL service (RDS). |
| **Security Group** | A virtual firewall around your AWS database controlling which IP addresses may connect. |

---

## 1. Prerequisites & Verification

1. **Windows 10/11** with **Windows PowerShell**.
2. **Docker Desktop** ([download here](https://www.docker.com/products/docker-desktop)). Install it, open it, and wait until the bottom-left status shows **Engine running**.
3. **AWS Account & AWS CLI v2** *(only needed later for Part C)*:
   ```powershell
   winget install -e --id Amazon.AWSCLI
   ```
   Close and reopen PowerShell after installing so the `aws` command is recognized.

### Verify Your Tools in PowerShell

Run these commands in Windows PowerShell:

```powershell
docker --version
docker run --rm hello-world
```

**What each command does:**
- `docker --version` — confirms the Docker CLI is installed and prints its version.
- `docker run --rm hello-world` — downloads a tiny test image, runs it, prints *"Hello from Docker!"*, and `--rm` automatically deletes the temporary test container afterwards.

> **PowerShell Tip (Line Continuation):** Throughout this guide, long commands use a backtick `` ` `` at the end of a line to continue onto the next line. Make sure there are **no spaces after the backtick**, or PowerShell will treat it as an error. You can also copy-paste multi-line blocks directly into PowerShell.

---

## PART A: Running PostgreSQL Locally in Docker

### Step A1: Create Persistent Storage and Start PostgreSQL 16

First, create a Docker volume so your database files are preserved even if you recreate the container:

```powershell
docker volume create pgdata
```

Now start a PostgreSQL 16 container named `pg-lab`:

```powershell
docker run -d --name pg-lab `
  -e POSTGRES_USER=student `
  -e POSTGRES_PASSWORD=Student@123 `
  -e POSTGRES_DB=shopdb `
  -p 5432:5432 `
  -v pgdata:/var/lib/postgresql/data `
  postgres:16
```

**What each flag means:**
- `docker run` — creates and starts a new container.
- `-d` — runs in *detached* (background) mode so your PowerShell prompt returns immediately.
- `--name pg-lab` — gives the container an easy-to-type name (`pg-lab`).
- `-e POSTGRES_USER=student` — creates the initial database superuser named `student`.
- `-e POSTGRES_PASSWORD=Student@123` — sets the password for `student` (required by the official Postgres image).
- `-e POSTGRES_DB=shopdb` — automatically creates an empty database named `shopdb` on first startup.
- `-p 5432:5432` — maps Windows `localhost:5432` to container port `5432`. *(If port `5432` is already used on your PC, change this to `-p 5433:5432`.)*
- `-v pgdata:/var/lib/postgresql/data` — mounts the `pgdata` volume to Postgres's data directory inside the container.
- `postgres:16` — the official PostgreSQL 16 Docker image (downloaded automatically the first time).

---

### Step A2: Verify the Container Is Healthy

Wait about 10 seconds on first startup while PostgreSQL initializes the empty volume, then check:

```powershell
docker ps
docker logs pg-lab --tail 10
```

**What each command does:**
- `docker ps` — lists currently running containers. You should see `pg-lab` with status `Up ...` and ports `0.0.0.0:5432->5432/tcp`.
- `docker logs pg-lab --tail 10` — prints the last 10 log lines from the container. Look for `database system is ready to accept connections` at the end. *(Note: On very first boot, Postgres starts briefly to initialize `shopdb`, shuts down, and restarts—wait until you see `ready to accept connections` the second time.)*

---

### Step A3: Connect with `psql` and Validate Basic SQL

Open an interactive `psql` session inside the running container:

```powershell
docker exec -it pg-lab psql -U student -d shopdb
```

**What each part means:**
- `docker exec` — runs a command inside an already-running container (`pg-lab`).
- `-it` — keeps standard input open (`-i`) and attaches an interactive terminal (`-t`).
- `psql -U student -d shopdb` — starts the `psql` client as user `student` connected to database `shopdb`.

You will see the `shopdb=#` prompt. Notice a few essential `psql` backslash commands:
- `\l` — list all databases on the server
- `\dt` — list all tables in the current database
- `\d tablename` — show columns, types, and indexes for a table
- `\timing on` — display execution time (in milliseconds) after every SQL query
- `\q` — quit `psql` and return to PowerShell

Run this quick validation script at the `shopdb=#` prompt to confirm database creation, table creation, insert, select, update, delete, and cleanup all work:

```sql
SELECT version();
\l

CREATE TABLE test_ping (
  id   INT PRIMARY KEY,
  note TEXT NOT NULL
);

INSERT INTO test_ping (id, note) VALUES (1, 'hello'), (2, 'postgres');
SELECT * FROM test_ping;

UPDATE test_ping SET note = 'updated' WHERE id = 2;
DELETE FROM test_ping WHERE id = 1;
SELECT * FROM test_ping;

DROP TABLE test_ping;
```

**What this checks:**
- `SELECT version();` verifies you are running PostgreSQL 16.
- `\l` shows `shopdb` alongside default system databases (`postgres`, `template0`, `template1`).
- `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`, and `DROP TABLE` confirm full read/write SQL functionality before loading the case-study data.

---

## PART B: Data Modelling Case Study (Bad Schema vs. Good Schema)

In this lab, you model an **online retail shop**. You will first build a flat, unnormalized table—just like importing a giant CSV or spreadsheet directly into a database—and then measure what goes wrong as data grows.

### Step B1: Create the BAD Schema (One Flat Table)

Still inside `psql` (`shopdb=#`), turn query timing on and create `orders_bad`:

```sql
\timing on

CREATE TABLE orders_bad (
  order_id         SERIAL,
  order_date       DATE,
  customer_name    TEXT,
  customer_email   TEXT,
  customer_city    TEXT,
  product_name     TEXT,
  product_category TEXT,
  unit_price       NUMERIC(10,2),
  quantity         INT
);
```

**What this does and why it is a bad design:**
- `SERIAL` auto-increments an integer for each row, but notice there is **no `PRIMARY KEY`**, **no `UNIQUE` constraint**, **no `NOT NULL` checks**, and **no separate tables**.
- Every single order repeats the customer's full name, email, and city, plus the product's name, category, and price.
- This causes three classic **data anomalies**:
  1. **Update Anomaly:** If a customer changes their email or city, you must find and update *every* row for that customer. Missing even one row leaves contradictory data.
  2. **Insert Anomaly:** You cannot store a new customer or a new product until an order exists.
  3. **Delete Anomaly:** Deleting a customer's only order erases all record of that customer and product.

---

### Step B2: Load 500,000 Realistic Sample Rows

Use PostgreSQL's built-in `generate_series(1, 500000)` function to populate 500,000 orders across 5,000 customers and 200 products (~55 MB—a realistic lab size that demonstrates the exact physics of 50M+ row production tables):

```sql
INSERT INTO orders_bad (order_date, customer_name, customer_email, customer_city,
                        product_name, product_category, unit_price, quantity)
SELECT
  DATE '2024-01-01' + (g % 365),
  'Customer ' || (g % 5000),
  'customer' || (g % 5000) || '@example.com',
  (ARRAY['Bengaluru','Mumbai','Delhi','Chennai','Pune'])[1 + (g % 5)],
  'Product ' || (g % 200),
  (ARRAY['Electronics','Books','Toys','Clothing'])[1 + (g % 4)],
  round((10 + ((g % 200) % 90))::numeric, 2),
  1 + (g % 5)
FROM generate_series(1, 500000) g;

ANALYZE orders_bad;
```

**What each expression does:**
- `generate_series(1, 500000) g` — generates integers `1` through `500000`, aliased as `g`.
- `g % 5000` — modulo (remainder) operator; produces 5,000 distinct customers, each appearing in ~100 orders.
- `(ARRAY[...])[1 + (g % 5)]` — cycles cleanly across 5 cities (`1 + (g % 5)` because PostgreSQL arrays start at index `1`).
- `g % 200` and `10 + ((g % 200) % 90)` — creates 200 distinct products, each with one consistent category and unit price.
- `ANALYZE orders_bad;` — collects row and column statistics so PostgreSQL's query planner knows the table has 500,000 rows.

---

### Step B3: Inspect the Bad Table, Run Queries, and Measure

First, inspect the table structure and preview 5 rows:

```sql
\d orders_bad
SELECT * FROM orders_bad LIMIT 5;
```

Now run simple analytical queries (counting, grouping, and aggregating revenue):

```sql
SELECT COUNT(*) FROM orders_bad;

SELECT customer_city, COUNT(*) AS order_count
FROM orders_bad
GROUP BY customer_city
ORDER BY customer_city;

SELECT product_category, SUM(unit_price * quantity) AS revenue
FROM orders_bad
GROUP BY product_category
ORDER BY revenue DESC;
```

Next, run `EXPLAIN ANALYZE` on a targeted customer lookup and observe how PostgreSQL executes it:

```sql
EXPLAIN ANALYZE
SELECT * FROM orders_bad
WHERE customer_email = 'customer42@example.com';
```

**What to look for in the output:**
- **`Parallel Seq Scan on orders_bad`** — PostgreSQL had to read **all 500,000 rows** (`Rows Removed by Filter: ~166,633` per worker) just to find 100 rows!
- **`Execution Time`** — typically around **80–150 ms** on a laptop. Imagine a 50-million-row table (100x larger): a Sequential Scan would take several seconds per query and saturate disk I/O.

Now test the **Update Anomaly** directly:

```sql
EXPLAIN ANALYZE
UPDATE orders_bad
SET customer_email = 'customer42_new@example.com'
WHERE customer_email = 'customer42@example.com';

-- Revert the email back so our later comparison matches
UPDATE orders_bad
SET customer_email = 'customer42@example.com'
WHERE customer_email = 'customer42_new@example.com';
```

Notice it printed `UPDATE 100` (modifying 100 duplicated rows) and took ~200+ ms because it had to scan the entire table.

Finally, check the disk size of `orders_bad`:

```sql
SELECT pg_size_pretty(pg_total_relation_size('orders_bad')) AS bad_total_size;
```

Write down your measured values (`bad_total_size` is ~`55 MB`).

> **Why not just add indexes to `orders_bad`?**
> Even if you added 4–5 indexes onto `orders_bad`, every `INSERT` and `UPDATE` would become slower (updating multiple large B-tree indexes), storage would grow even larger than 55 MB, and you would **still** have duplicated customer/product data and update anomalies. *No amount of indexing can fix a broken schema.*

---

### Step B4: Build the GOOD Schema (Normalized 3NF Design)

Now split the single flat table into three clean, purpose-built tables:
1. `customers` — stores each customer once
2. `products` — stores each product once
3. `orders` — stores only transactional facts (`order_date`, `customer_id`, `product_id`, `quantity`)

```sql
CREATE TABLE customers (
  customer_id SERIAL PRIMARY KEY,
  name        TEXT NOT NULL,
  email       TEXT NOT NULL UNIQUE,
  city        TEXT
);

CREATE TABLE products (
  product_id SERIAL PRIMARY KEY,
  name       TEXT NOT NULL UNIQUE,
  category   TEXT NOT NULL,
  unit_price NUMERIC(10,2) NOT NULL CHECK (unit_price >= 0)
);

CREATE TABLE orders (
  order_id    SERIAL PRIMARY KEY,
  order_date  DATE NOT NULL,
  customer_id INT NOT NULL REFERENCES customers(customer_id),
  product_id  INT NOT NULL REFERENCES products(product_id),
  quantity    INT NOT NULL CHECK (quantity > 0)
);
```

**What each constraint does:**
- `PRIMARY KEY` — uniquely identifies each row and automatically creates a fast unique index.
- `NOT NULL` — rejects incomplete records with missing names, dates, or quantities.
- `UNIQUE` — prevents duplicate customer emails or product names (and auto-creates an index on `email` and `name`).
- `CHECK (unit_price >= 0)` / `CHECK (quantity > 0)` — enforces business rules right inside the database so bad app code cannot insert negative prices or zero-quantity orders.
- `REFERENCES` (Foreign Key) — guarantees every order points to a real `customer_id` and `product_id`.

*(Notice we have not created the secondary indexes on `orders` yet—in production, bulk-loading large tables **before** adding non-unique indexes is faster and creates cleaner index trees!)*

---

### Step B5: Migrate Data from Bad to Good, Then Index

Load the unique customers (5,000 rows) and products (200 rows) first, refresh statistics, and then populate `orders` (500,000 rows):

```sql
INSERT INTO customers (name, email, city)
SELECT DISTINCT customer_name, customer_email, customer_city
FROM orders_bad;

INSERT INTO products (name, category, unit_price)
SELECT DISTINCT product_name, product_category, unit_price
FROM orders_bad;

ANALYZE customers;
ANALYZE products;

SELECT COUNT(*) AS customers_count FROM customers;
SELECT COUNT(*) AS products_count  FROM products;
```

Now load the 500,000 orders by joining `orders_bad` to `customers` and `products` to look up their integer IDs *(this takes ~30–50 seconds because PostgreSQL verifies 1,000,000 foreign key references)*:

```sql
INSERT INTO orders (order_date, customer_id, product_id, quantity)
SELECT b.order_date, c.customer_id, p.product_id, b.quantity
FROM orders_bad b
JOIN customers c ON c.email = b.customer_email
JOIN products  p ON p.name  = b.product_name;
```

Now create the Foreign Key indexes on `orders` and run `ANALYZE orders;`:

```sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_orders_product  ON orders(product_id);
ANALYZE orders;
```

**Why add these two indexes?** PostgreSQL automatically indexes `PRIMARY KEY` and `UNIQUE` columns, but it does **not** automatically index `FOREIGN KEY` columns on the child table (`orders`). Adding `idx_orders_customer` and `idx_orders_product` makes customer order history lookups and joins instant.

---

### Step B6: Re-Run the Queries and Compare

Run the exact same customer lookup with `EXPLAIN ANALYZE`:

```sql
SELECT COUNT(*) FROM orders;

EXPLAIN ANALYZE
SELECT o.*
FROM orders o
JOIN customers c USING (customer_id)
WHERE c.email = 'customer42@example.com';
```

**What to look for:**
- **`Index Scan using customers_email_key`** finds the 1 matching customer instantly.
- **`Bitmap Index Scan on idx_orders_customer`** jumps straight to that customer's 100 orders instead of reading 500,000 rows.
- **`Execution Time`** drops from **~80–150 ms** down to **< 1 ms** (often **0.15–0.50 ms**—over 100x faster!).

Now test updating that customer's email:

```sql
EXPLAIN ANALYZE
UPDATE customers
SET email = 'customer42_new@example.com'
WHERE email = 'customer42@example.com';

-- Revert back
UPDATE customers
SET email = 'customer42@example.com'
WHERE email = 'customer42_new@example.com';
```

Notice it modifies **`1 row`** in **< 1 ms**, with zero chance of leaving 99 other rows out of sync!

Now re-run the city and category aggregations, and compare total storage:

```sql
SELECT c.city, COUNT(*) AS order_count
FROM orders o
JOIN customers c USING (customer_id)
GROUP BY c.city
ORDER BY c.city;

SELECT p.category, SUM(p.unit_price * o.quantity) AS revenue
FROM orders o
JOIN products p USING (product_id)
GROUP BY p.category
ORDER BY revenue DESC;

SELECT
  pg_size_pretty(
    pg_relation_size('orders')
    + pg_relation_size('customers')
    + pg_relation_size('products')
  ) AS good_tables_only,
  pg_size_pretty(
    pg_total_relation_size('orders')
    + pg_total_relation_size('customers')
    + pg_total_relation_size('products')
  ) AS good_total_with_indexes;
```

> **Real-World Engineering Nuance (OLTP vs. Analytics):**
> Look closely at the `GROUP BY city` and `GROUP BY category` timings. Notice that scanning all 500,000 rows in `orders_bad` had no join, whereas `orders JOIN customers` does a fast hash join across 500,000 rows (so full-table aggregations can be similar or slightly slower on 3NF).
> - **For daily application workloads (OLTP)**—lookups, inserts, updates, integrity—**3NF normalization wins overwhelmingly**.
> - **For massive analytical reporting (OLAP, 10M–100M+ rows)**, professionals keep 3NF as the source of truth and add **Materialized Views**, **date partitioning** (`PARTITION BY RANGE (order_date)`), or a read-only **Star Schema** warehouse!

---

### Step B7: Multi-Table Analytical Query (Top 5 Customers)

Run a realistic business query joining all three normalized tables:

```sql
SELECT
  c.name,
  c.city,
  COUNT(*) AS order_count,
  SUM(p.unit_price * o.quantity) AS total_spent
FROM orders o
JOIN customers c USING (customer_id)
JOIN products  p USING (product_id)
GROUP BY c.customer_id, c.name, c.city
ORDER BY total_spent DESC
LIMIT 5;
```

**Why `GROUP BY c.customer_id, c.name, c.city`?** Grouping by `customer_id` ensures two different customers who happen to share the same name are never accidentally merged into one row.

---

### Step B8: Record Your Comparison & Create a Safe PowerShell Backup

Fill in your observed numbers in this comparison table:

| Measure | Bad Schema (`orders_bad`) | Good Schema (`customers` + `products` + `orders`) |
|---|---|---|
| **Table data size (no indexes)** | ~55 MB | ~25 MB (**55% smaller**) |
| **Total size (with all indexes)** | ~55 MB (0 indexes) | ~43 MB (5 indexes included) |
| **Email lookup plan** | Parallel Seq Scan (500,000 rows) | Index Scan + Bitmap Index Scan (100 rows) |
| **Email lookup execution time** | *(your ms, e.g. ~127 ms)* | *(your ms, e.g. < 1 ms)* |
| **Rows modified to update 1 email** | 100 rows (slow + risky) | 1 row (instant + consistent) |
| **Data integrity checks** | None | PK, FK, UNIQUE, NOT NULL, CHECK |

Exit `psql` with `\q`:

```sql
\q
```

Now back up your database safely from **Windows PowerShell**.

> **Important PowerShell Warning:** Do **not** run `docker exec pg-lab pg_dump ... > file.sql` in Windows PowerShell 5.1! PowerShell's `>` operator buffers all output through memory and writes **UTF-16LE with a BOM**, which is slow and can fail when restoring with `psql`. Instead, write a compressed custom-format dump inside the container and copy it out with `docker cp`:

```powershell
docker exec pg-lab pg_dump -U student -Fc -f /tmp/shopdb.dump shopdb
docker cp pg-lab:/tmp/shopdb.dump .\shopdb.dump
Get-Item .\shopdb.dump
```

**What each command does:**
- `pg_dump -U student -Fc -f /tmp/shopdb.dump shopdb` — exports `shopdb` in PostgreSQL's compressed binary *custom format* (`-Fc`, ~10 MB instead of ~50 MB) directly inside the container.
- `docker cp pg-lab:/tmp/shopdb.dump .\shopdb.dump` — copies the binary dump file cleanly to your current PowerShell directory without PowerShell altering the file encoding.

*(Optional local restore check)* To verify your backup works:

```powershell
docker exec pg-lab psql -U student -d postgres -c "CREATE DATABASE shopdb_restore;"
docker run --rm -v "${PWD}:/backup" --network container:pg-lab postgres:16 `
  pg_restore -h localhost -U student -d shopdb_restore /backup/shopdb.dump
docker exec pg-lab psql -U student -d shopdb_restore -c "SELECT COUNT(*) FROM orders;"
```

---

> **Tip: Using an AI Assistant While Practising**
> When learning SQL or debugging slow queries, paste your table definitions (`\d orders`) and `EXPLAIN ANALYZE` output into an AI assistant and ask *"Why did PostgreSQL choose a Seq Scan here?"* or *"Which index would help this `WHERE` clause?"* **Never** paste real passwords, AWS access keys, or confidential customer data.

---

## PART C: PostgreSQL on AWS (RDS)

> **Pause Note & Cost Warning:** Complete Parts A and B in Docker first. Only run Part C when you have an AWS account and CLI credentials ready. Use `db.t3.micro` (Free Tier eligible on new accounts, otherwise billed hourly) and **always run Step C8 cleanup** when finished so AWS does not continue charging you.

### Step C1: Create an IAM User and Access Keys (AWS Console)

1. Sign in to the AWS Management Console (**never** use the root account for CLI work).
2. Open **IAM** -> **Users** -> **Create user** (for example `pg-lab-user`).
3. Attach policies **AmazonRDSFullAccess** and EC2 Security Group permissions (for a quick lab setup, **AmazonEC2FullAccess** temporarily instead of read-only, because Step C3 creates and deletes a Security Group; in production, scope to least privilege). *(If your organization or training sandbox already created your IAM user, check your IAM group permissions first—you may only need to generate an access key.)*
4. Open the user -> **Security credentials** -> **Create access key** -> choose **Command Line Interface (CLI)**.
5. Copy the **Access Key ID** and **Secret Access Key**. Never commit them to Git or share them.

---

### Step C2: Configure the AWS CLI in PowerShell

```powershell
aws configure
```

Enter your **AWS Access Key ID**, **AWS Secret Access Key**, default region (for example `us-east-1` for N. Virginia or `ap-south-1` for Mumbai—note that many training/sandbox accounts restrict resources to `us-east-1`), and output format `json`.

Verify your credentials work:

```powershell
aws sts get-caller-identity
```

**What this does:** Calls AWS Security Token Service (`sts`) and returns your AWS Account ID and IAM user ARN, confirming PowerShell can authenticate with AWS.

---

### Step C3: Lock Down Access with a Security Group (Your IP Only)

Find your current public IP address, locate your default VPC, and create a Security Group allowing PostgreSQL port `5432` **only** from your IP:

```powershell
$myip = (Invoke-RestMethod https://checkip.amazonaws.com).Trim()
$vpc  = aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query "Vpcs[0].VpcId" --output text

$sg = aws ec2 create-security-group --group-name pg-lab-sg `
  --description "Postgres lab security group" --vpc-id $vpc --query GroupId --output text

aws ec2 authorize-security-group-ingress --group-id $sg `
  --protocol tcp --port 5432 --cidr "$myip/32"

Write-Output "Allowed IP: $myip/32 | Security Group: $sg"
```

**What each line does:**
- `Invoke-RestMethod https://checkip.amazonaws.com` — fetches your public IPv4 address; `.Trim()` removes trailing whitespace/newlines.
- `describe-vpcs ... --query "Vpcs[0].VpcId"` — finds your account's default Virtual Private Cloud ID.
- `create-security-group` — creates a virtual firewall (`pg-lab-sg`) and saves its ID in `$sg`.
- `authorize-security-group-ingress ... --cidr "$myip/32"` — opens TCP port `5432` for **exact** single IP `/32`. **Never** open `0.0.0.0/0` (the entire internet) on a database port.

---

### Step C4: Launch the Amazon RDS PostgreSQL Instance

```powershell
aws rds create-db-instance `
  --db-instance-identifier pg-lab-rds `
  --engine postgres `
  --db-instance-class db.t3.micro `
  --allocated-storage 20 `
  --master-username student `
  --master-user-password 'Student#12345' `
  --db-name shopdb `
  --vpc-security-group-ids $sg `
  --publicly-accessible `
  --backup-retention-period 0
```

**What each flag means:**
- `--engine postgres` — creates a managed PostgreSQL instance using the latest supported version (e.g. `18.x`). Your `postgres:16` `pg_restore` client works cleanly with it, or you can add `--engine-version 16` to match your local container version exactly.
- `--db-instance-class db.t3.micro` — smallest general-purpose instance size (lowest cost).
- `--allocated-storage 20` — 20 GB SSD storage.
- `--master-user-password 'Student#12345'` — wrapped in **single quotes** so PowerShell never treats special characters like `$` as variable names.
- `--publicly-accessible` — assigns a public DNS name so your laptop can connect *(lab only; production databases stay inside private subnets)*.
- `--backup-retention-period 0` — disables automated daily snapshots to keep the lab simple and fast to delete.

---

### Step C5: Wait Until RDS Is Ready and Fetch the Endpoint

RDS provisioning takes roughly **5 to 10 minutes**. Run `wait` so PowerShell pauses automatically until AWS marks the database `available`:

```powershell
aws rds wait db-instance-available --db-instance-identifier pg-lab-rds

$endpoint = aws rds describe-db-instances --db-instance-identifier pg-lab-rds `
  --query "DBInstances[0].Endpoint.Address" --output text

$endpoint
```

---

### Step C6: Connect and Restore Your Backup Using Docker

You do **not** need to install `psql` on Windows—reuse your `postgres:16` Docker image as a temporary client!

To restore your local `shopdb.dump` directly into AWS RDS:

```powershell
docker run --rm -v "${PWD}:/backup" -e PGPASSWORD='Student#12345' postgres:16 `
  pg_restore -h $endpoint -U student -d shopdb --no-owner --no-privileges /backup/shopdb.dump
```

**What `--no-owner --no-privileges` does:** Ensures `pg_restore` does not try to apply local superuser ownership rules that managed AWS RDS restricts.

Now open an interactive `psql` prompt connected to AWS RDS:

```powershell
docker run -it --rm -e PGPASSWORD='Student#12345' postgres:16 `
  psql -h $endpoint -U student -d shopdb
```

---

### Step C7: Compare Local Docker vs. AWS RDS

Inside RDS `psql`, enable `\timing on` and re-run the `EXPLAIN ANALYZE` queries from Steps B3 and B6:

```sql
\timing on
EXPLAIN ANALYZE SELECT * FROM orders_bad WHERE customer_email = 'customer42@example.com';
EXPLAIN ANALYZE SELECT o.* FROM orders o JOIN customers c USING (customer_id) WHERE c.email = 'customer42@example.com';
\q
```

**What you will observe (verified on AWS RDS `db.t3.micro`):**
- The **total round-trip time** (`Time: ... ms` printed by `\timing`) is higher over the internet (`~306–367 ms` from India to `us-east-1`) than on `localhost`.
- Inside the query plan, **`Execution Time` on the RDS server** shows the exact same lesson: **`52.293 ms`** Parallel Seq Scan on `orders_bad` vs. **`0.290 ms`** Index + Bitmap Scan on normalized `orders` + `customers` (**~180x faster**)!

---

### Step C8: Clean Up Everything (Do Not Skip!)

Delete the RDS instance first, wait for deletion to complete (otherwise AWS will block deleting the Security Group because it is still attached), then delete the Security Group and local Docker lab resources:

```powershell
aws rds delete-db-instance --db-instance-identifier pg-lab-rds `
  --skip-final-snapshot --delete-automated-backups

aws rds wait db-instance-deleted --db-instance-identifier pg-lab-rds

aws ec2 delete-security-group --group-id $sg

docker stop pg-lab
docker rm pg-lab
docker volume rm pgdata
Remove-Item .\shopdb.dump -ErrorAction SilentlyContinue
```

Finally, open the **AWS Console -> IAM -> Users -> your lab user -> Security credentials** and **deactivate or delete** the lab access key.

---

## Troubleshooting (Windows PowerShell + Docker + AWS)

| Problem | Likely Cause & Fix |
|---|---|
| `error during connect: ... dockerDesktopLinuxEngine` | Docker Desktop is not running. Open Docker Desktop and wait until it says *Engine running*. |
| `port is already allocated` | Another PostgreSQL instance is using port `5432`. Run `docker rm -f pg-lab` or change `-p 5432:5432` to `-p 5433:5432`. |
| `FATAL: the database system is starting up` | You ran `docker exec` immediately on first boot before `initdb` finished. Wait 5–10 seconds and retry. |
| PowerShell syntax error after backtick `` ` `` | Extra space after `` ` `` at the end of a line. Remove trailing spaces or put the command on one line. |
| `pg_dump > backup.sql` hangs or fails to restore | Windows PowerShell 5.1 `>` writes slow UTF-16LE with BOM. Use `pg_dump -Fc -f /tmp/shopdb.dump` + `docker cp` instead. |
| `aws` is not recognized | Close and reopen PowerShell after installing AWS CLI v2. |
| `UnauthorizedOperation` / `AccessDenied` on `describe-vpcs` or `rds` | Check your region (`aws configure get region`)—training/sandbox accounts often restrict access to `us-east-1`, and Step C3 needs EC2 Security Group write permissions. |
| `psql` to RDS times out | Your public IP changed or Security Group blocks `5432`. Re-run Step C3's `authorize-security-group-ingress` with your new IP. |
| Password fails if it has `$` or `!` | Always wrap passwords in **single quotes** (`'...'`) in PowerShell so `$` is not expanded as a variable. |

---

## Key Takeaways

1. **Poor schema design causes problems no index can fully fix**—duplicate data bloats disk/RAM and causes update, insert, and delete anomalies.
2. **Normalization (3NF) + targeted Foreign Key indexes** shrinks table size (`55 MB` -> `25 MB` table data), enforces integrity via `PK`/`FK`/`UNIQUE`/`CHECK`, and cuts targeted lookups from **~100+ ms** to **< 1 ms**.
3. **Always match the model to the workload:** start with clean 3NF for transactions, bulk-load before indexing, and layer partitioning or summary views when scaling to tens of millions of rows.
4. **PostgreSQL performance starts with data modelling, not tuning.**
