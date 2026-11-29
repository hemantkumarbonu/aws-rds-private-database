# Private Amazon RDS MySQL Database for an App Server

## Problem
A shop application needs a database that keeps its data safely, takes backups, and is **not reachable from the internet**. Only the application server should be able to connect to it.

## Solution
Create an **Amazon RDS MySQL** database (a managed database: AWS handles the installation, backups and patching) with **public access disabled**. A security group allows port 3306 **only from the app server's security group**.

## Architecture

<img width="1657" height="896" alt="rds-architecture" src="https://github.com/user-attachments/assets/6fff25ab-270c-457e-927a-c440ae4ab5b7" />


| Part | Details |
|---|---|
| App server | `app-server` (EC2, Amazon Linux 2023, security group `app-sg`) |
| Database | `shop-db` (RDS MySQL, micro instance, 20 GiB) |
| Database name | `shopdb` |
| Security group `app-sg` | SSH 22 from my IP |
| Security group `rds-sg` | MySQL/Aurora 3306 from `app-sg` only |
| Public access | **No** |

## Key concepts
- **RDS**: a managed relational database service. AWS handles backups, patching and failover.
- **Endpoint**: the address an application uses to reach the database.
- **Security group referencing**: the database allows only machines that carry the `app-sg` security group.
- **Publicly accessible: No**: the database gets no public IP address.
- **Snapshot**: a saved copy of the database that can be restored later.

## Steps
1. Created two security groups: `app-sg` (SSH from my IP) and `rds-sg` (3306 from `app-sg`)
2. Launched the EC2 instance `app-server` with `app-sg`
3. Created the RDS MySQL database `shop-db` with Public access set to **No** and `rds-sg` attached
4. Installed the MySQL client on the app server
5. Connected to the database through its endpoint
6. Created the database `shopdb` and a table, inserted rows and queried them
7. Tested the security: changed the `rds-sg` rule so the app server was blocked, confirmed the connection failed, then restored the rule
8. Took a manual snapshot
9. Deleted the database, the snapshot and the servers to avoid charges

## Commands used

```bash
sudo dnf install -y mariadb105                       # install the MySQL client
mysql --version                                      # check the client is installed
mysql -h <endpoint> -u admin -p                      # connect to the database
mysql -h <endpoint> -u admin -p --connect-timeout=5  # connect, give up after 5 seconds
```

SQL used inside the database:

```sql
SHOW DATABASES;
CREATE DATABASE shopdb;
USE shopdb;
CREATE TABLE customers (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50), city VARCHAR(50));
INSERT INTO customers (name, city) VALUES ('Ravi', 'Hyderabad'), ('Anita', 'Chennai');
SELECT * FROM customers;
```

## Screenshots

<img width="1365" height="767" alt="Screenshot 2026-11-29 132642" src="https://github.com/user-attachments/assets/5fb0bf3f-b35c-44b6-80a9-bfba5e24e280" />


<img width="1365" height="767" alt="Screenshot 2026-11-29 122141" src="https://github.com/user-attachments/assets/f814f81f-177d-4040-9e20-260a2112e2cc" />


Table data returned from the database:

<img width="1365" height="767" alt="Screenshot 2026-11-29 122141" src="https://github.com/user-attachments/assets/b46521e3-7539-4126-91db-fbfc957e0ebf" />


Connectivity and security details (Publicly accessible: No):

<img width="1365" height="767" alt="Screenshot 2026-11-29 132642" src="https://github.com/user-attachments/assets/b1648446-f00a-464e-b7ff-01938baa5524" />


Connection fails after the `rds-sg` rule was changed:

<img width="1365" height="761" alt="Screenshot 2026-11-29 132838" src="https://github.com/user-attachments/assets/44ec829e-7388-4ff7-b3dd-64722598e8ed" />

## Problems I faced and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| `shopdb` was missing in `SHOW DATABASES` | I left the Initial database name empty while creating RDS | Created it with `CREATE DATABASE shopdb;` |

## What I learned
- The difference between RDS and installing a database on EC2 myself
- How to keep a database private and still let the application use it
- How security group referencing protects the database tier
- How to connect with the MySQL client and run basic SQL
- What a snapshot is and why backups matter

## Clean up
Deleted the RDS instance (without a final snapshot), deleted the manual snapshot, terminated the EC2 instance and deleted both security groups to avoid charges. The database password was **never** uploaded to GitHub.

## Tools
AWS (RDS, EC2, Security Groups, VPC), MySQL, Linux
