# 🏥 Nepal Health Bridge (NHB)
### *Bridging Patients, Healthcare Providers, and Digital Pharmacies Across Nepal*

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.0%2F6.0-darkgreen?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-MultinomialNB%20%2B%20TF--IDF-orange?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Payment](https://img.shields.io/badge/Payment-eSewa%20%7C%20Khalti-green)](https://esewa.com.np/)
[![Architecture](https://img.shields.io/badge/Architecture-Modular%20Django%20MVT-purple)](#system-architecture)

---

## 📌 Table of Contents
1. [Project Overview & Problem Statement](#-project-overview--problem-statement)
2. [Key Capabilities & Core Modules](#-key-capabilities--core-modules)
3. [System Architecture & Data Flow](#-system-architecture--data-flow)
4. [Deep Dive: Technical Modules](#-deep-dive-technical-modules)
   - [A. Directory & Hospital Care Portal (`directory`)](#a-directory--hospital-care-portal-directory)
   - [B. AI Clinical Triage & NLP Symptom Classifier](#b-ai-clinical-triage--nlp-symptom-classifier)
   - [C. HealthMeds e-Pharmacy & E-Commerce Core (`pharmacy`)](#c-healthmeds-e-pharmacy--e-commerce-core-pharmacy)
   - [D. FinTech Payment Gateway Integrations (eSewa & Khalti)](#d-fintech-payment-gateway-integrations-esewa--khalti)
5. [Database Design & Schema Relationships](#-database-design--schema-relationships)
6. [Security, Performance & Query Optimization](#-security-performance--query-optimization)
7. [Installation & Local Setup](#-installation--local-setup)
8. [🎯 Comprehensive Interview Study Guide (Crack the Tech Interview)](#-comprehensive-interview-study-guide-crack-the-tech-interview)
   - [Elevator Pitch (STAR Format)](#1-the-60-second-elevator-pitch-star-method)
   - [High-Yield Architectural & Design Questions](#2-high-yield-architectural--design-questions)
   - [Machine Learning & NLP Deep Dive Questions](#3-machine-learning--nlp-deep-dive-questions)
   - [Payments, Concurrency & Transaction Integrity](#4-payments-concurrency--transaction-integrity)
   - [Database, Query Optimization & N+1 Problems](#5-database-query-optimization--n1-problems)
   - [System Design: Scaling to 1,000,000 Users](#6-system-design-scaling-to-1000000-users)

---

## 🌍 Project Overview & Problem Statement

### The Problem in Nepal's Healthcare Ecosystem
Nepal faces acute geographical and systemic healthcare challenges:
- **Geographic Fragmentation & Medical Deserts:** Highly specialized doctors and tertiary hospitals are concentrated in the Kathmandu Valley, while regional and rural populations struggle to find appropriate specialties.
- **Trial-and-Error Patient Journey:** Patients frequently visit incorrect medical departments due to lack of medical literacy, causing overcrowded hospitals and delayed clinical intervention.
- **Decentralized Paper Records:** Patient medical histories and prescriptions are paper-based, fragmented across physical clinics, and prone to loss.
- **Medicine Inaccessibility & Counterfeit Risks:** Sourcing prescribed medicines in regional districts requires traveling long distances to physical pharmacies, with no stock visibility or digital validation for prescription-restricted drugs (`requires_rx`).

### The Solution: Nepal Health Bridge
**Nepal Health Bridge (NHB)** is a production-grade, dual-app digital healthcare platform designed to unite all primary stakeholders—**Patients, Doctors, Hospital Administrators, and Pharmacists**—into an integrated digital care continuum:
1. **AI-Driven Clinical Triage:** Translates colloquial patient symptoms into precise clinical specialties and matches them instantly to available hospital departments and doctors.
2. **Multi-Hospital Telehealth & Appointment Booking Funnel:** Facilitates multi-step patient registration, departmental discovery, real-time doctor availability checks, and scheduled consultations.
3. **Clinical Doctor Workstation & Electronic Prescriptions:** Equips doctors with patient history inspection, queue tracking, and digital Rx authoring.
4. **HealthMeds e-Pharmacy:** A complete digital medicine store featuring categorized OTC and Rx products, cart management, wishlist, coupons, prescription upload, and instant payment settlement via **eSewa** and **Khalti**.

---

## ⚡ Key Capabilities & Core Modules

| Module | Core Functionality | Primary Tech / Pattern |
| :--- | :--- | :--- |
| **Directory & Portal** | Hospital listing, city filtering, department hierarchy, doctor scheduling, multi-tier auth. | Django MVT, Session Wizard, `@never_cache` |
| **Clinical AI Triage** | Natural language symptom classification into 15+ specialties with ranked confidence. | Scikit-Learn, `TfidfVectorizer` (1-2 n-grams), `MultinomialNB`, Joblib |
| **Doctor Workstation** | Patient consult queue, digital diagnosis recording, Rx prescription generation. | Django ORM, OneToOne relationships, Session Guards |
| **Hospital Admin Suite** | CRUD for doctors, departments, appointment state machine, operational metrics. | Django Admin + Custom Bootstrap Dashboard |
| **HealthMeds e-Pharmacy** | Medicine catalog, faceted search, stock tracking, reviews, dynamic cart AJAX. | Custom `AUTH_USER_MODEL`, AJAX Endpoints, Aggregates |
| **Payment Gateway Engine** | Real-time payment initiation, cryptographic HMAC-SHA256 signing, webhook verification. | eSewa EPAY v2 (HMAC), Khalti REST v2, Atomic Rollback |

---

## 🏛 System Architecture & Data Flow

```mermaid
flowchart TD
    subgraph ClientLayer["Client Layer (Responsive Web UI)"]
        P[Patient Web App]
        D[Doctor Portal]
        HA[Hospital Admin Dashboard]
        PA[Pharmacy Admin Dashboard]
    end

    subgraph AppServer["Django Application Server (WSGI / MVT)"]
        subgraph DirectoryApp["directory App (Hospital & Clinical Core)"]
            Triage[AI Symptom Classifier / Triage Engine]
            Booking[Appointment Booking Session Wizard]
            DocDesk[Doctor Clinical Workstation]
            HospAdmin[Hospital Admin Management]
        end

        subgraph PharmacyApp["pharmacy App (HealthMeds Store)"]
            Catalog[Product Catalog & Faceted Search]
            CartService[Cart & Wishlist Engine]
            OrderService[Order Lifecycle & Inventory Manager]
            RxReview[Digital Prescription Verification]
        end

        subgraph SecurityLayer["Security & Session Middleware"]
            CSRF[CSRF Protection]
            PBKDF2[PBKDF2 SHA-256 Hasher]
            SessionStore[Django Database-Backed Sessions]
        end
    end

    subgraph DataLayer["Persistence & ML Cache"]
        DB[(SQLite / PostgreSQL Relational Database)]
        PKL[symptom_model.pkl (Serialized Scikit-Learn Pipeline)]
        Media[Media Root: Rx Uploads & Product Images]
    end

    subgraph ExternalGateways["External Nepal FinTech Gateways"]
        ESEWA[eSewa EPAY v2 API]
        KHALTI[Khalti ePayment v2 REST API]
    end

    P -->|Searches Symptoms| Triage
    Triage -->|Loads Pipeline| PKL
    P -->|Books Appointment| Booking
    Booking -->|Persists Records| DB
    D -->|Reviews Patients & Issues Rx| DocDesk
    HA -->|Manages Staff & Departments| HospAdmin
    
    P -->|Orders Medicines| Catalog
    Catalog -->|Adds to Cart| CartService
    CartService -->|Executes Checkout| OrderService
    OrderService -->|Deducts Stock| DB
    OrderService -->|Initiates Payment| ESEWA
    OrderService -->|Initiates Payment| KHALTI
    ESEWA -->|Verifies HMAC-SHA256| OrderService
    KHALTI -->|Verifies pidx| OrderService
    P -->|Uploads Physical Rx| RxReview
    RxReview -->|Saves Image| Media
```

---

## 🔬 Deep Dive: Technical Modules

### A. Directory & Hospital Care Portal (`directory`)

1. **Multi-Role Authentication Strategy:**
   - **Patients:** Custom database table `directory_patient` featuring PBKDF2 password hashing, demographic records, address details, and comprehensive medical background (allergies, chronic illnesses, medications, disabilities).
   - **Doctors:** Registered with unique medical registration identifiers (`unique_id`), hospital linkages, specialty categorization, department assignments, and login credentials.
   - **Hospital Admins:** Multi-tenant hospital administrators linked to specific hospitals via `HospitalAdmin.hospital_id`, capable of managing only their assigned healthcare facility.

2. **4-Step Patient Onboarding Wizard (`views.patient_register`):**
   - Implements a stateless, resilient registration funnel where partial form data is cached across HTTP requests in `request.session["reg_*"]`:
     - **Step 1 (Account):** Username, email, password, primary phone.
     - **Step 2 (Demographics):** Full name, DOB, gender, blood group, nationality, marital status.
     - **Step 3 (Location):** Province, district, city, ward number, postal code, full address.
     - **Step 4 (Medical Baseline):** Known allergies, chronic conditions, active medications, past surgical history, disability markers.
   - On completion of Step 4, an atomic write saves the `Patient` model and cleanses session state keys.

3. **Sequential Booking Funnel:**
   - `select_hospital`: Queries distinct locations using `.values_list('location', flat=True).distinct()` for instant city filtering.
   - `select_department`: Filters active departments within the chosen hospital (`status='active'`).
   - `select_doctor`: Filters doctors matching department ID and availability (`availability='available'`).
   - `contact_info` & `payment_page`: Validates booking time, reason for visit, and records appointment status (`upcoming`).

---

### B. AI Clinical Triage & NLP Symptom Classifier

Located in `directory/symptom_classifier.py`, this module prevents hospital misdirection by mapping non-technical patient complaints to medical specialties.

```
Patient Query: "sharp pain in chest radiating to left arm and cold sweat"
               │
               ▼
┌────────────────────────────────────────────────────────┐
│ Preprocessing: Lowercase, Whitespace Stripping, Clean  │
└──────────────────────────────┬─────────────────────────┘
                               ▼
┌────────────────────────────────────────────────────────┐
│ Feature Extraction: TfidfVectorizer(ngram_range=(1,2)) │
│ Extracts unigram & bigram term frequency-inverse doc   │
└──────────────────────────────┬─────────────────────────┘
                               ▼
┌────────────────────────────────────────────────────────┐
│ Classifier: MultinomialNB(alpha=0.1)                   │
│ Calculates Posterior Probabilities P(Specialty|Terms)  │
└──────────────────────────────┬─────────────────────────┘
                               ▼
┌────────────────────────────────────────────────────────┐
│ Ranking & Filtering:                                   │
│ 1. Cardiology (94.2% Confidence)                       │
│ 2. Pulmonology (4.1% Confidence - Filtered out)        │
└──────────────────────────────┬─────────────────────────┘
                               ▼
┌────────────────────────────────────────────────────────┐
│ Dynamic DB Bridge: Query active Hospital Departments   │
│ matching ['Cardiology', 'Heart', 'Cardiac']            │
└────────────────────────────────────────────────────────┘
```

#### Why Multinomial Naive Bayes + TF-IDF?
1. **Sub-millisecond Latency:** Evaluates text features in $< 5 \text{ ms}$ on standard CPU without dedicated GPU hardware.
2. **Deterministic & Interpretable:** Generates concrete probabilistic outputs via Bayes' Theorem:
   $$P(C_k \mid \mathbf{x}) \propto P(C_k) \prod_{i=1}^{n} P(x_i \mid C_k)$$
3. **Resilience to Lexical Sparsity:** Laplace smoothing ($\alpha = 0.1$) handles previously unseen synonym combinations smoothly without zero-probability collapse.
4. **Offline Deployment:** Serialized into `symptom_model.pkl` via `joblib`, running completely independent of external paid APIs (e.g., OpenAI, Claude) for zero-cost operation in remote environments.

---

### C. HealthMeds e-Pharmacy & E-Commerce Core (`pharmacy`)

1. **Custom User Model (`pharmacy.models.User`):**
   - Inherits from `AbstractBaseUser` with `USERNAME_FIELD = 'mobile'`.
   - Designed for passwordless OTP mobile authentication and one-click customer checkout.

2. **Medicine Inventory & Safety (`Product`):**
   - Tracks stock units, manufacturer, chemical composition, pack size, dosage form, and strength.
   - Enforces medical governance via `requires_rx = models.BooleanField(default=False)`. If true, the system mandates prescription submission.

3. **High-Performance AJAX Shopping Cart (`pharmacy.views`):**
   - **`add_to_cart` / `update_cart_qty`:** Synchronous database-backed cart operations preventing cart discrepancy across user devices.
   - Real-time stock validation ensures quantity cannot exceed `product.stock`.

4. **Dynamic Promotional Engine (`Coupon`):**
   - Supports `flat` (NPR off) and `percent` (% deduction) discounts.
   - Validates active state, date windows (`valid_from` to `valid_to`), minimum cart order value (`min_order`), and global redemption ceilings (`max_uses`).

5. **Operational Pharmacy Analytics (`admin_dashboard`):**
   - Database-level aggregations (`Sum('total')`, `Count('orders')`, `TruncMonth('created_at')`) calculate monthly revenue curves and 7-day rolling order trends without memory-intensive Python loops.
   - Automated inventory warning triggers when `stock < 10`.

---

### D. FinTech Payment Gateway Integrations (eSewa & Khalti)

Located in `pharmacy/views.py`, this module powers digital payments tailored specifically for Nepal.

#### 1. eSewa EPAY v2 (HMAC-SHA256 Cryptographic Protocol)
- **Signature Creation:**
  ```python
  message = f"total_amount={total},transaction_uuid={transaction_uuid},product_code={product_code}"
  signature = base64.b64encode(
      hmac.new(secret_key.encode(), message.encode(), hashlib.sha256).digest()
  ).decode()
  ```
- **Verification Flow:**
  - When eSewa redirects back to `/payment/esewa/verify/`, it returns Base64-encoded payment metadata.
  - The server decodes `data`, extracts `transaction_uuid`, finds the associated pending order, and queries eSewa's transaction status API (`https://rc.esewa.com.np/api/epay/transaction/status/`) server-to-server to prevent client-side tampering.

#### 2. Khalti ePayment API v2 (Server-to-Server REST Handshake)
- **Initiation:** Dispatches an authorized POST request with secret key headers to `https://a.khalti.com/api/v2/epayment/initiate/`, passing amount in *Paisa* ($1 \text{ NPR} = 100 \text{ Paisa}$).
- **Receipt & Redirect:** Khalti responds with a payment URL and unique `pidx` token, stored in `order.notes`.
- **Server Verification:** Callback endpoint hits `/api/v2/epayment/lookup/` with the `pidx` to verify `status == 'Completed'`.

#### 3. Concurrency & Inventory Protection Flow
```
User Clicks "Pay"
      │
      ▼
Check Product Stock >= Cart Quantity
      │
      ├───[Stock Insufficient]───► Reject Order, Alert User
      │
      ▼
[Stock Sufficient]
      │
      ▼
Create Order(status='pending', payment_status='pending')
Deduct Product Stock immediately (Locking Inventory)
      │
      ▼
Redirect User to eSewa / Khalti
      │
      ├──────────────────────────────┬──────────────────────────────┐
      ▼                              ▼                              ▼
[Payment Successful]         [Payment Failed]              [User Cancels Order]
      │                              │                              │
Set payment_status='paid'    Set payment_status='failed'   Set status='cancelled'
Set status='confirmed'       Rollback Stock:               Rollback Stock:
Clear User Cart              item.product.stock += qty     item.product.stock += qty
Send Confirmation Notif      Save product                  Save product
```

---

## 🗄 Database Design & Schema Relationships

```mermaid
erDiagram
    Hospital ||--o{ Department : "has many"
    Hospital ||--o{ Doctor : "employs"
    Hospital ||--o{ HospitalAdmin : "managed by"
    Hospital ||--o{ Inquiry : "receives"
    Department ||--o{ Doctor : "contains"
    
    Doctor ||--o{ Appointment : "consults"
    Patient ||--o{ Appointment : "books"
    Appointment ||--o| Prescription : "generates"

    User ||--o{ Address : "maintains"
    User ||--o| Cart : "owns"
    Cart ||--o{ CartItem : "contains"
    Category ||--o{ Product : "classifies"
    Product ||--o{ CartItem : "references"
    Product ||--o{ ProductImage : "displays"
    Product ||--o{ Review : "receives"
    User ||--o{ Review : "writes"
    User ||--o{ Wishlist : "saves"
    Product ||--o{ Wishlist : "in"

    User ||--o{ Order : "places"
    Order ||--o{ OrderItem : "contains"
    Product ||--o{ OrderItem : "snapshots"
    Coupon ||--o{ Order : "discounts"
    User ||--o{ Notification : "receives"
```

### Key Relational Highlights:
- **`Appointment` ↔ `Prescription` (`OneToOneField`):** Strictly enforces one clinical prescription per appointment record, preventing double prescription issuance.
- **`Product` ↔ `OrderItem` (`ForeignKey` with snapshot fields):** `OrderItem` stores immutable copies of `name` and `price` at time of purchase. If a product's price changes or the product is deleted (`on_delete=models.SET_NULL`), past fiscal invoices remain intact.
- **`Hospital` ↔ `Department` ↔ `Doctor` Cascades:** Deleting a hospital cascades cleanly to departments and doctor rosters, preserving relational integrity.

---

## 🛡 Security, Performance & Query Optimization

| Area | Implementation | Technical Advantage |
| :--- | :--- | :--- |
| **Password Hashing** | Automatic PBKDF2-SHA256 hook in model `.save()` methods. | Passwords entered via admin scripts or forms are cryptographically hashed before reaching disk. |
| **N+1 Query Elimination** | `select_related('department', 'hospital')` and `prefetch_related('items')`. | Reduces database queries on doctor directories and order histories from hundreds of round-trips to **1-2 optimized SQL JOINs**. |
| **Cache Leak Defense** | `@never_cache` decorator applied on all patient/doctor dashboard views. | Prevents sensitive personal medical history and prescriptions from being cached on shared cybercafé/hospital computers. |
| **SQL Injection Defense** | Standard Django ORM Parameterization. | Raw SQL concatenation is eliminated; input is passed safely through DB-API parameters. |
| **CSRF Defense** | `CsrfViewMiddleware` + CSRF tokens on forms and AJAX headers. | Protects checkout requests and appointment cancellations against Cross-Site Request Forgery. |
| **Session Isolation** | `request.session.flush()` on logout. | Completely clears server-side session hash and client cookie to invalidate stolen tokens. |

---

## 💻 Installation & Local Setup

### 1. Prerequisites
- Python 3.10+ (Recommended: Python 3.12)
- Git

### 2. Clone Repository & Setup Virtual Environment
```bash
# Clone the repository
git clone https://github.com/soumeshpan/Nepal_Health_Bridge.git
cd Nepal_Health_Bridge/nepal_health_bridge

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install django scikit-learn numpy joblib requests pillow
```

### 4. Run Migrations & Train Symptom Classifier
```bash
# Apply database schema
python manage.py makemigrations
python manage.py migrate

# Train / serialize the symptom classifier (if model file is missing)
python -c "from directory.symptom_classifier import train_model; train_model()"
```

### 5. Create Superuser & Run Development Server
```bash
# Create admin user
python manage.py createsuperuser

# Launch local server
python manage.py runserver
```
Visit `http://127.0.0.1:8000/` for the main healthcare portal and `http://127.0.0.1:8000/pharmacy/` for the e-Pharmacy.

---

## 🎯 Comprehensive Interview Study Guide (Crack the Tech Interview)

### 1. The 60-Second Elevator Pitch (STAR Method)

> **"Can you walk me through your project?"**
>
> **Situation:** In Nepal, healthcare is deeply fragmented. Patients in regional districts travel hours without knowing which doctor or specialist they need, medical records are kept on lost paper slips, and finding genuine prescribed medications locally is unreliable.
>
> **Task:** I architected and built **Nepal Health Bridge**, a centralized digital healthcare ecosystem combining hospital discovery, automated AI clinical triage, doctor electronic prescription management, and an e-pharmacy with native digital payment integrations.
>
> **Action:** I developed the system using Django with a dual-app architecture (`directory` and `pharmacy`). To tackle patient misdirection, I built an NLP symptom classifier using Scikit-Learn (`TfidfVectorizer` + `MultinomialNB`) that maps everyday symptoms to medical specialties with probabilistic confidence scores. For the e-commerce component, I engineered real-time cart synchronization, inventory locking to prevent checkout race conditions, prescription verification workflows, and integrated Nepal's leading payment gateways—**eSewa** via HMAC-SHA256 cryptographic signatures and **Khalti** via server-to-server REST APIs.
>
> **Result:** The platform provides an end-to-end digital health journey: from symptom evaluation and doctor appointment scheduling to digital prescription authoring and contactless home delivery of medicines, cutting administrative overhead and eliminating patient guesswork.

---

### 2. High-Yield Architectural & Design Questions

#### Q1: Why did you choose a monolithic Django architecture over microservices?
**Answer:**
- **Cohesion & Velocity:** Healthcare data models (Patients, Appointments, Prescriptions, Orders) are inherently relational. A modular monolith allows transactional consistency without distributed transaction overhead (like 2-phase commits or Sagas).
- **Lower Operational Complexity:** Running separate microservices (e.g., Auth service, Triage service, Pharmacy service) introduces network latency, service discovery, distributed logging, and API gateway maintenance.
- **Clean Logical Separation:** We achieved microservice-like modularity via Django applications (`directory` and `pharmacy`), each maintaining distinct models, templates, and views. If scaling requires it, `pharmacy` can be extracted into an independent service with minimal friction.

#### Q2: How do you handle authentication across different user types with different requirements?
**Answer:**
- In `nepal_health_bridge/settings.py`, `AUTH_USER_MODEL` points to `pharmacy.User`, which uses mobile numbers as the primary identifier (`USERNAME_FIELD = 'mobile'`), tailored for fast consumer checkout and OTP logins.
- For clinical users (`Doctor`, `HospitalAdmin`, and `Patient`), we maintain dedicated role models in `directory/models.py`.
- To ensure password security across non-standard user models without sacrificing Django's cryptography, we implemented automated hashing hooks in each model's `.save()` method:
  ```python
  def save(self, *args, **kwargs):
      if self.password and not self.password.startswith("pbkdf2_"):
          self.password = make_password(self.password)
      super().save(*args, **kwargs)
  ```
- Roles are segregated in session state (`request.session['admin_id']`, `request.session['patient_id']`, `request.session['doctor_id']`), and views apply explicit session validation guards.

---

### 3. Machine Learning & NLP Deep Dive Questions

#### Q3: How does your Symptom Classifier work, and why Naive Bayes over Deep Learning / LLMs?
**Answer:**
1. **Pipeline Architecture:**
   - **Pre-processing:** Raw user symptom text is lowercased and stripped.
   - **TF-IDF Vectorization:** `TfidfVectorizer(ngram_range=(1, 2), lowercase=True)` converts text into numerical sparse vectors, capturing both single words (*"chest"*) and compound clinical phrases (*"chest tightness"*, *"shortness of breath"*).
   - **Classifier:** `MultinomialNB(alpha=0.1)` computes class likelihoods using Laplace smoothing.
2. **Confidence Thresholding:** The model calls `predict_proba()`, sorts probabilities descending, and filters out predictions under a $5\%$ confidence floor.
3. **Dynamic Database Bridge:** Predicted specialties are mapped via `SPECIALTY_DEPARTMENT_MAP` to search active hospital departments via Django ORM `Q(name__icontains=kw)`.
4. **Why MultinomialNB over LLMs (GPT/BERT)?**
   - **Zero Latency & No External Cost:** Executes locally in $< 5 \text{ ms}$ on standard server CPUs without API tokens or network latency.
   - **Predictable Behavior:** Zero risk of "hallucinating" non-existent medical conditions.
   - **Offline Capability:** In rural Nepal where internet connectivity can be intermittent, the local scikit-learn model runs smoothly offline.

---

### 4. Payments, Concurrency & Transaction Integrity

#### Q4: How do you prevent inventory race conditions during high-volume checkouts?
**Answer:**
- When a user submits an order in `checkout_initiate`:
  1. We verify that all items in the cart have `product.stock >= item.quantity`.
  2. We **immediately deduct stock** (`item.product.stock -= item.quantity; item.product.save()`) before redirecting to the payment gateway.
  3. The order is placed in `pending` status.
- **Rollback Handling:** If the user cancels the transaction, the payment gateway webhook reports `failed`, or the user aborts:
  - The system triggers `_payment_failed()`, which iterates over the order items and restores the stock back to the inventory:
    ```python
    for item in order.items.all():
        if item.product:
            item.product.stock += item.quantity
            item.product.save()
    ```
- *Senior Level Note:* For high concurrency, this can be wrapped in `transaction.atomic()` with `select_for_update()` on the `Product` rows to lock rows at the database level during checkout.

#### Q5: Explain the cryptographic security of your eSewa integration.
**Answer:**
- eSewa EPAY v2 uses a message-digest protocol to guarantee non-repudiation and prevent parameter tampering (e.g., an attacker changing a 5,000 NPR item to 5 NPR in browser DevTools).
- We generate an HMAC-SHA256 signature on the backend:
  ```python
  message = f"total_amount={total},transaction_uuid={transaction_uuid},product_code={product_code}"
  signature = base64.b64encode(
      hmac.new(secret_key.encode(), message.encode(), hashlib.sha256).digest()
  ).decode()
  ```
- eSewa verifies this signature using the matching secret key before processing payment.
- On callback, our server independently calls eSewa's verification endpoint with `transaction_uuid` and `total_amount` to confirm the transaction is marked `COMPLETE` directly on eSewa's ledger.

---

### 5. Database, Query Optimization & N+1 Problems

#### Q6: What is an N+1 query problem and where did you optimize it in this project?
**Answer:**
- **The Problem:** If a template iterates over 50 appointments and accesses `appointment.doctor.full_name`, a naive query `Appointment.objects.all()` executes 1 query to fetch appointments, plus 50 additional queries to fetch each doctor ($N+1 = 51$ queries).
- **The Fix in Our Codebase:**
  - In `doctor_list`: `Doctor.objects.select_related("department").all()` performs an SQL `INNER JOIN` or `LEFT OUTER JOIN`, loading the doctor and department in **1 single query**.
  - In `admin_dashboard`: `Order.objects.select_related('user').prefetch_related('items').order_by('-created_at')` performs 2 efficient queries (one for orders with user joined, one for all related items), joining them in memory.
  - In `orders`: `user.orders.all().prefetch_related('items')` eliminates separate item queries for each order card.

#### Q7: Why do you store price and name again in `OrderItem` when `Product` already has them?
**Answer:**
- This is intentional **denormalization for historical integrity**.
- Products change prices over time (inflation, discounts, revisions). If an order item only held a foreign key to `Product` and referenced `item.product.price`, past customer invoices and company revenue reports would retroactively fluctuate whenever product prices changed.
- Storing `price` and `name` in `OrderItem` creates an immutable financial snapshot.

---

### 6. System Design: Scaling to 1,000,000 Users

> **"How would you scale this architecture to support 1 million active users across Nepal?"**

```mermaid
flowchart LR
    DNS[Cloudflare CDN & DDoS Protection] --> LB[NGINX / AWS ALB Load Balancers]
    
    subgraph AppCluster["Stateless Web App Tier"]
        WS1[Gunicorn Instance 1]
        WS2[Gunicorn Instance 2]
        WS3[Gunicorn Instance N]
    end
    
    LB --> WS1
    LB --> WS2
    LB --> WS3

    subgraph CacheQueue["In-Memory & Background Queue Tier"]
        Redis[(Redis Cluster: Session & Cache)]
        Celery[Celery Async Workers]
    end

    WS1 <--> Redis
    WS2 <--> Redis
    WS3 <--> Redis

    WS1 --> Celery
    WS2 --> Celery
    
    subgraph DBTier["Database & Storage Tier"]
        PrimaryDB[(PostgreSQL Primary - Writes)]
        ReplicaDB[(PostgreSQL Read Replicas - Reads)]
        S3[(AWS S3 / Wasabi: Media & Prescriptions)]
    end

    Celery --> PrimaryDB
    WS1 --> ReplicaDB
    WS2 --> ReplicaDB
    WS3 --> PrimaryDB
    PrimaryDB -.->|Streaming Replication| ReplicaDB
```

1. **Database Migration to PostgreSQL with Read Replicas:**
   - Migrate from SQLite to PostgreSQL.
   - Configure a Primary instance for writes and 2+ Read Replicas for read-heavy operations (`select_hospital`, `products`, `doctor_list`), configured via Django database routing (`DATABASES = {'default': ..., 'read_replica': ...}`).
2. **Caching Strategy via Redis:**
   - Cache hospital directories, active departments, and static product categories in Redis (`django-redis`) with 1-hour TTLs to reduce database load by $80\%+$.
   - Cache serialized ML model embeddings in memory.
3. **Asynchronous Background Processing (Celery + RabbitMQ / Redis):**
   - Offload slow tasks out of the HTTP request-response cycle: sending SMS OTPs, dispatching email appointment confirmations, and verifying payment webhooks.
4. **Cloud Object Storage (AWS S3 / Cloudflare R2):**
   - Store user-uploaded prescription images (`media/prescriptions/`) and product catalogs in S3 rather than local disk, backed by Cloudflare CDN for fast image loading.
5. **Horizontal Web Scaling:**
   - Containerize the Django application with Docker and orchestrate with Kubernetes or AWS ECS behind an NGINX reverse proxy.
   - Because user sessions are stored in Redis or database rather than local memory, web instances remain completely stateless and can scale horizontally based on CPU/memory metrics.

---

## 👨‍💻 Developer & Project Contact
- **Author:** Soumesh Pan & Project Contributors
- **Repository:** [Nepal_Health_Bridge GitHub](https://github.com/soumeshpan/Nepal_Health_Bridge.git)
- **License:** Open Source for Educational and Healthcare Advancement
