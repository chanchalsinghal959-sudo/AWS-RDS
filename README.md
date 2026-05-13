# 🚀 AWS DMS: MySQL (RDS) → Amazon S3 Data Migration

> **Full Load + CDC (Change Data Capture)** — Step-by-step hands-on project documentation

---

## 📋 Project Overview

This project demonstrates how to use **AWS Database Migration Service (DMS)** to migrate data from a **MySQL RDS database** to an **Amazon S3 bucket** using two approaches:

| Task | Description |
|------|-------------|
| **Full Load** | Transfer all existing data from RDS to S3 in one shot |
| **CDC (Change Data Capture)** | Automatically capture new inserts/updates from MySQL and stream them as new CSV files to S3 in real-time |

---

## 🏗️ Architecture

```
+------------------+       +-------------------------+       +------------------+
|   MySQL          |       |      AWS DMS            |       |   Amazon S3      |
|   Workbench      | ───▶  |   Replication Instance  | ───▶  |   Bucket         |
|   (Data Insert)  |       |                         |       |   /folder/       |
+------------------+       |  ┌─────────────────┐   |       |   *.csv files    |
         │                 |  │ Source Endpoint  │   |       +------------------+
         ▼                 |  │  (MySQL RDS)     │   |
+------------------+       |  └─────────────────┘   |
|   Amazon RDS     |       |  ┌─────────────────┐   |
|   (MySQL DB)     |       |  │ Target Endpoint  │   |
+------------------+       |  │  (Amazon S3)     │   |
                           |  └─────────────────┘   |
                           +-------------------------+
                                      │
                             +------------------+
                             |    IAM Role      |
                             |  S3FullAccess    |
                             +------------------+
```

---

## 🛠️ AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon RDS** | MySQL database hosting |
| **MySQL Workbench** | Connect to RDS and insert/manage data |
| **Amazon S3** | Destination for migrated data (CSV files) |
| **IAM** | Role & permissions for DMS to access S3 |
| **AWS DMS** | Orchestrates data migration from RDS → S3 |

---

## 📖 Step-by-Step Setup

### Step 1 — Amazon RDS: MySQL Database Setup

1. Open **RDS** in the AWS Console
2. Create a new **MySQL** database instance
3. After creation, copy the **Endpoint URL**
4. In the **Security Group**, add an inbound rule for port `3306` (MySQL) to allow external connections

---

### Step 2 — Connect MySQL Workbench to RDS

1. Open **MySQL Workbench** → create a **New Connection**:

   | Field | Value |
   |-------|-------|
   | Hostname | RDS Endpoint URL |
   | Port | `3306` |
   | Username | `admin` |
   | Password | Password set during RDS creation |

2. Test the connection → ✅ Success
3. Create a new **Schema (Database)**
4. Create a **Table** inside it
5. Insert **sample rows** into the table

---

### Step 3 — Amazon S3: Bucket & Folder Setup

1. Open **S3** in the AWS Console
2. Create a **new bucket**:
   - Choose a unique name
   - Select a region (must match RDS and DMS regions)
3. Inside the bucket, create an **empty folder** — this will be the DMS target path where CSV files land

---

### Step 4 — IAM: Role & Permission Setup

1. Open **IAM** → create a **New Role**
2. Trusted Entity: `AWS Service → DMS`
3. Attach the following permission policy:
   - ✅ `AmazonS3FullAccess`
4. Note the **Role ARN** — it will be used in the DMS Target Endpoint configuration

---

### Step 5 — DMS: Create a Replication Instance

1. Open **AWS DMS** → go to **Replication Instances**
2. Create a new instance:
   - Instance class: e.g., `dms.t3.micro`
   - VPC: same VPC as RDS
3. Wait until status becomes **`available`** ✅

---

### Step 6 — DMS: Create Endpoints

#### 6.1 Source Endpoint (MySQL RDS)

| Field | Value |
|-------|-------|
| Endpoint Type | Source |
| Engine | MySQL |
| Server Name | RDS Endpoint URL |
| Port | `3306` |
| Username | `admin` |
| Password | RDS Password |
| Database Name | Your database name |

→ **Test Connection** ✅

#### 6.2 Target Endpoint (Amazon S3)

| Field | Value |
|-------|-------|
| Endpoint Type | Target |
| Engine | Amazon S3 |
| Bucket Name | Your S3 bucket name |
| Bucket Folder | Your folder name |
| Service Access Role ARN | IAM Role ARN from Step 4 |

→ **Test Connection** ✅

---

### Step 7 — DMS Task 1: Full Load

1. Go to **Database Migration Tasks** in DMS
2. Create a new task:
   - **Task Type:** `Full Load`
   - **Replication Instance:** (from Step 5)
   - **Source Endpoint:** MySQL RDS
   - **Target Endpoint:** S3
   - **Table Mappings:** Select your schema and table
3. Task starts automatically on creation
4. After completion → check your S3 folder for the `.csv` file containing all RDS data ✅

---

### Step 8 — DMS Task 2: CDC (Change Data Capture)

1. Create another new task in DMS:
   - **Task Type:** `CDC Only` *(or `Full Load + CDC`)*
   - **Replication Instance:** Same instance
   - **Source Endpoint:** MySQL RDS
   - **Target Endpoint:** S3
   - Enable **CDC Settings**

2. Start the task → insert new rows in MySQL Workbench
3. A **new CSV file** appears automatically in your S3 folder containing only the newly inserted rows ✅

**How CDC works:**

```
MySQL Workbench → Insert/Update Row → DMS detects change → New CSV → S3 bucket folder
```

---

## ✅ Key Learnings

- **Full Load** transfers all existing data from source to target in a single operation
- **CDC** tracks real-time changes — every new row insert generates a new CSV file in S3 automatically
- IAM Role with proper permissions is **mandatory** — without it, DMS cannot write to S3
- The Replication Instance, Source Endpoint, and Target Endpoint must all be in the **same AWS region**
- Always remember to open **port 3306** in the RDS Security Group for inbound connections

---

## 📁 Output Format

Migrated data lands in S3 as `.csv` files:

```
s3://your-bucket-name/
└── your-folder/
    ├── full-load-data.csv       ← Full Load output
    ├── cdc-change-001.csv       ← CDC output (per change batch)
    └── cdc-change-002.csv
```

---

*Documentation prepared after completing a hands-on AWS DMS lab.*
