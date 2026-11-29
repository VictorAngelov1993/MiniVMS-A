# 🏢 MiniVMS-A

**MiniVMS** is a full-stack Vendor Management System (VMS) built with **Spring Boot**, **Spring Security**, and **Thymeleaf**. It demonstrates the complete end-to-end lifecycle of managing contract labor—from job posting creation and candidate submission to work orders, time sheet approval, multi-currency invoice previews, and automated budget-validated invoice payments via a standalone **Payment Service** microservice.

---

## 🏗️ System Architecture

The repository is structured as a multi-service application communicating over a shared Docker bridge network (`minivms-net`):

- **`mini-vms` (Port `8080`)**: The main web application handling role-based user authentication, job postings, candidate submissions, work orders, time sheets, invoice generation, PDF export, and external currency conversion.
- **`payment-service` (Port `8081`)**: A standalone REST microservice responsible for buyer budget management, invoice payment validation/processing, and payment history retrieval, secured via JWT service-to-service authentication.

---

## 🛠️ Tech Stack

- **Backend (Core & Microservice):** Java (17+ / 21), Spring Boot, Spring Data JPA, Spring Security, Spring Events, Spring Scheduling (`@Scheduled`), Aspect-Oriented Programming (AOP), Spring Cloud OpenFeign, REST APIs, JWT (Authentication & Service-to-Service Authorization), PDF Export
- **External Integrations:** Frankfurter API (`api.frankfurter.dev`) for live reference currency exchange rates
- **Frontend:** Thymeleaf, HTML5, CSS3
- **Database:** MySQL
- **Build & Containerization:** Maven, Docker

---

## ⏰ Scheduled Tasks

`mini-vms` runs background `@Scheduled` jobs to keep work orders and buyer invoice reminders up to date:

| Scheduler Class | Schedule | What It Does |
| :--- | :--- | :--- |
| **`WorkOrderScheduler`** (`closeExpiredWorkOrders`) | Daily at midnight (`cron = "0 0 0 * * *"`) | Closes work orders whose end date has passed via `WorkOrderService.closeExpiredWorkOrders()`. |
| **`ApprovedTimeSheetReminderScheduler`** (`checkApprovedTimesheetsForAllBuyers`) | On startup (`initialDelay = 0`) and every hour (`fixedRate = 3,600,000 ms`) | Refreshes and tracks each buyer's count of approved time sheets awaiting invoicing (`uninvoicedApprovedCounts`), with on-demand refresh support (`refreshForBuyer` / `refreshForBuyerUuid`). |

## 👥 User Roles & Responsibilities

MiniVMS operates on three distinct role-based permission levels:

| Role | Purpose | Key Responsibilities |
| :--- | :--- | :--- |
| **Buyer** | Client organization hiring external labor | Creates job postings, reviews submitted candidates, issues Work Orders, approves/rejects time sheets, manages company budget, generates/submits invoices for payment, and fetches/exports payment receipts as PDF. |
| **Supplier** | Staffing agency / vendor supplying talent | Creates and maintains candidate (**Job Seeker**) profiles and submits candidates to open job postings. |
| **Worker** | Contractor performing the assigned work | Links to an active Work Order during registration and logs/submits weekly worked hours on time sheets for approval. |

---

## 🚀 Getting Started

### Prerequisites

- **Java JDK 17+** (Java 21 recommended)
- **Maven 3.x** (or the included Maven Wrapper `./mvnw` / `.\mvnw.cmd`)
- **MySQL** running locally on port `3306`
- **Docker Desktop** (Recommended for running both services together)

### Installation & Docker Setup

> **Note:** The instructions below are configured to run both `mini-vms` and `payment-service` as connected Docker containers communicating with a local MySQL instance via `host.docker.internal`.

#### 1. Clone the Repository

```bash
git clone https://github.com/VictorAngelov1993/MiniVMS-A.git
```
#### 2. Configure Database Connections

Verify or update your MySQL credentials in `application.properties` for both **`mini-vms`** and **`payment-service`**:

```properties
spring.datasource.url=jdbc:mysql://host.docker.internal:3306/YOUR_DATABASE_NAME?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=YOUR_DATABASE_USERNAME
spring.datasource.password=YOUR_DATABASE_PASSWORD
```

#### 3. Package & Build Docker Images

Make sure **Docker Desktop** is running, then build the JAR files and Docker images for both services (the repository already includes configured `Dockerfile` definitions in each module):

**Build `mini-vms`:**

```bash
cd mini-vms
./mvnw clean package
docker build -t minivms:local .
cd ..
```

**Build `payment-service`:**

```bash
cd payment-service
./mvnw clean package
docker build -t payment-service:local .
cd ..
```

*(On Windows PowerShell, use `.\mvnw.cmd clean package` instead of `./mvnw clean package`.)*

#### 4. Create the Docker Network & Start the Containers

1. **Create the shared Docker bridge network:**

   ```bash
   docker network create minivms-net
   ```

2. **Start `payment-service` first:**
   *(The application properties are configured to read runtime environment variables; you may replace the default local development secrets below with your own.)*

   ```bash
   docker run -d --name payment-service --network minivms-net -p 8081:8081 -e APP_JWT_SECRET="Hrv93ld1lrVF3R4798cBNM1tkLXwGcva5z1HVSrnJnY=" -e APP_JWT_CLIENT_ID="minivms-client" -e APP_JWT_CLIENT_SECRET="rHzBhC9Zb9KXgoqpeW285xYmePiURFMRGNIgveMZdN8=" payment-service:local
   ```

3. **Start `mini-vms` second:**

   ```bash
   docker run -d --name minivms --network minivms-net -p 8080:8080 -e APP_JWT_SECRET="Hrv93ld1lrVF3R4798cBNM1tkLXwGcva5z1HVSrnJnY=" -e PAYMENT_SERVICE_URL="http://payment-service:8081" minivms:local
   ```

#### 5. Access the Application

Open your browser and navigate to:

```text
http://localhost:8080
```

---

## 📖 Complete Workflow Guide (Testing the Application)

While in production each role is managed by separate organizations and users, you can test the entire end-to-end lifecycle locally by registering an account for each role.

### Phase 1: Buyer Creates a Job Posting
1. Navigate to the **Register** page, select the **Buyer** role, and complete registration.
2. Log in with your **Buyer** account.
3. Go to **Job Postings** and click **Create Job Posting**.
4. Fill out the job details (e.g., *Title: Java Backend Developer*, *Description*, *Start/End Dates*, *Pay Rate*) and submit.

### Phase 2: Supplier Submits a Candidate
1. Log out and register a new account selecting the **Supplier** role.
2. Log in with your **Supplier** account.
3. Go to **Job Seekers** -> **Create Job Seeker** and add candidate details (name, contact info, skill set).
4. Go to **Job Postings**, select the Buyer's active job posting, and click **Submit Candidate**.
5. Choose the newly created **Job Seeker** and submit.

### Phase 3: Buyer Issues a Work Order
1. Log out and log back in as the **Buyer**.
2. Open the **Job Posting** and select the submitted candidate.
3. Click **Create Work Order** (adjust the pay rate or notes if needed) and confirm.
4. Copy or note down the generated **Work Order ID** (e.g., `WO-001`).

### Phase 4: Worker Registration & Time Sheet Submission
1. Log out and navigate to **Register**.
2. Select the **Worker** role—an additional **Work Order ID** input field will appear.
3. Enter the **Work Order ID** (`WO-001`) and complete registration.
4. Log in as the **Worker** and go to **Time Sheets**.
5. Select the active time sheet, enter your worked hours, and click **Submit for Approval**.

### Phase 5: Buyer Approves the Time Sheet
1. Log back in as the **Buyer**.
2. Navigate to **Time Sheets** to view pending submissions.
3. Click **View/Edit** on the Worker's submitted time sheet and click **Approve** (or **Reject**).

### Phase 6: Buyer Funds Account Budget via Payment Service
1. Navigate to your **Profile** page to interact with the **Payment Service**.
2. Add funds to your **Budget**, then verify the updated balance in the budget overview.

### Phase 7: Buyer Generates & Submits an Invoice
1. Once budget is available and time sheets are approved, go to **Invoices** -> **Create Invoice**.
2. Select the **Supplier** who represents the worker from the dropdown menu and click **Generate Invoice**.
3. Review the invoice summary and click **Confirm & Submit Invoice**.

### Phase 8: Multi-Currency Invoice Preview (Frankfurter API)
1. Open the newly created invoice (currently in **`Created`** status).
2. View the calculated invoice total converted into **4 different currencies** in real time via the **Frankfurter Exchange Rate API**.

### Phase 9: Invoice Payment Processing
1. On the invoice details page, click **Send for Payment**.
2. The `payment-service` validates the Buyer's available budget:
   - If the Buyer has **sufficient budget**, the invoice is **Paid** and the budget is updated.
   - If the Buyer has **insufficient budget**, the invoice payment is **Rejected**.

### Phase 10: Fetch Past Payments & Export PDF Receipt
1. Go to your **Profile** page and click **Get Payment**.
2. Enter an **Invoice ID** and click **Fetch Payment**.
3. Once the payment record is retrieved, click to **download the payment receipt as a PDF**.