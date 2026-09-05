Welcome to the Smart-Inventory-Demand-Analytics-System wiki!
Smart Inventory & Demand Intelligence System — Master Product Roadmap

================================================================================
PRODUCT VISION
================================================================================

This is NOT a college-only CRUD project.

The target product is a deployable, multi-tenant B2B SaaS platform for retailers,
shopkeepers, wholesalers, distributors and small warehouses.

Core business problem:

Businesses often know their current stock, but do not know what they will need next,
when they will run out, or how much they should reorder.

The product should evolve from:

Inventory Management → Inventory Intelligence → Inventory Decision Support

Core loop:

Observe → Analyze → Predict → Detect Risk → Recommend → Simulate → Act → Learn

Final product promise:

Use real sales, inventory and supplier data to predict demand, identify
stockout/overstock risk, and recommend when and how much a business should reorder.

================================================================================
CURRENT STATUS
================================================================================

Core Java + OOP + DSA                          — DONE
MySQL + JDBC                                   — DONE
Spring Boot + REST API                         — DONE
React/Vite dashboard                           — DONE / operational
Analytics                                      — DONE
AI Demand Prediction                           — DONE as MVP (mocked inference)
Inventory Risk Detection                       — DONE
Authentication / API guard                     — PRESENT (SHA-256, UUID bearer token)
Reorder recommendation / what-if endpoints     — EXISTING MVP functionality
Phase 8 AI UX (React panel)                   — DONE

Spring Boot — port 8080
Python ML service — port 5000
React/Vite — port 5173

Maven path: C:\Users\srish\apache-maven-3.9.16-bin\apache-maven-3.9.16\bin\mvn.cmd
Run backend: mvn.cmd spring-boot:run (from backend/ directory)
Run frontend: node node_modules\vite\bin\vite.js (from frontend/ directory)
Run ML service: python app.py (from ml-service/ directory, with venv activated)

Important existing gaps:

- ML inference uses mocked lag_1_sales=2.0 — MUST be replaced with real DB queries (Phase 9)
- Some Spring services use new instead of @Autowired (do not refactor unless asked)
- Product search does Java-side linear scan (not DB-level)
- Analytics uses a fixed 30-day demand window
- Categories have no DAO/controller
- ConsoleApp.java is legacy — do NOT refactor unless explicitly requested
- Missing import InventoryRiskReport fixed in AnalyticsService.java on 2026-09-02

================================================================================
DEVELOPMENT RULES FOR THE AI CODING AGENT
================================================================================

This roadmap is the SOURCE OF TRUTH for project direction.

1. Always inspect the existing repository before changing anything.
2. Never assume a feature is missing until the code is checked.
3. Never delete or rewrite working functionality just to implement a new phase.
4. Reuse the existing architecture and naming conventions.
5. Do not introduce JPA, Hibernate or Spring Data. The project uses RAW JDBC.
6. Do not add Maven dependencies unless explicitly justified and necessary.
7. Do not create speculative abstractions.
8. Do not refactor ConsoleApp.java unless explicitly requested.
9. Do not jump to later phases.
10. Implement ONE phase/sub-phase at a time.

After each implementation:
- compile/build
- run relevant tests
- verify API behavior
- verify frontend behavior when applicable
- check database changes
- update this roadmap's status

Never claim something is complete without actually verifying it.
If something is already implemented, verify it and mark it DONE instead of rebuilding it.
Keep the system usable after every phase.
Prefer small, production-oriented changes over huge rewrites.

Security, privacy and tenant isolation are mandatory before real external businesses use the system.
Redis must be treated as a planned infrastructure component, not as the primary database. MySQL remains the source of truth.
Never cache private tenant data without including organization/tenant identity in the cache key.
Never put secrets, passwords, database credentials or API keys in source code, seed data or frontend code.
All important business actions must have a clear API → service → DAO/database path and must be transaction-safe.
Every AI/business recommendation must be traceable to the input data and calculation/model output that produced it.
Production flows must not depend on the developer's localhost machine, local filesystem or hardcoded ports/credentials.
Database migrations/schema changes must be versioned and documented; never silently break existing data.
Any background job, cache, notification or ML process must fail safely without corrupting inventory or financial records.

================================================================================
IMPLEMENTATION CONTRACT
================================================================================

A. FINAL PRODUCT MODULES

Public SaaS Website
Authentication
Organization/Business Management
User Management + RBAC
Product Management
Category Management
Supplier Management
Customer Management
Sales / Orders
Inventory Management
Inventory Transactions / Audit Trail
Purchase Orders
Demand Forecasting
Inventory Risk Detection
Intelligent Reorder Recommendations
Business Alerts
What-If Inventory Simulator
Operational Analytics Dashboard
Supplier Intelligence
Supplier Communication & Procurement
Supplier Portal / Supplier Network Integration
Platform-wide Anonymous Statistics
Audit / Data Quality
Performance / Caching
Security
Testing
Deployment / Monitoring

B. SOURCE OF TRUTH

MySQL             = permanent business data and source of truth
Raw JDBC          = database access layer
Spring Boot       = authentication, authorization, business logic and REST APIs
Python service    = ML training/inference only; must not become the business database
React             = presentation and user interaction; never trust frontend authorization
Redis             = temporary/cache/fast-access layer only; always rebuildable from MySQL

C. CORE DATA MODEL

The final schema should conceptually contain at least:
- organizations
- users
- roles/permissions
- categories
- products
- suppliers
- customers
- orders
- order_items
- sales
- inventory_transactions
- purchase_orders
- purchase_order_items
- purchase_requests
- supplier_responses
- predictions/forecast_runs
- inventory_risks
- reorder_recommendations
- alerts
- audit_logs

Every tenant-owned table must contain an organization/tenant reference.
Shared platform metadata must be explicitly separated from tenant data.
Inventory must be derived from controlled stock-changing transactions, not arbitrary edits.

D. BUSINESS EVENT RULES

Sale:
  Create order/order items → validate stock → reduce stock →
  create SALE transaction → record sale → commit atomically.

Stock Receipt:
  Validate purchase order → increase stock → create RESTOCK/RECEIPT transaction →
  update PO received quantity/status → commit atomically.

Return:
  Validate original sale → increase inventory → create RETURN transaction → update records atomically.

Adjustment:
  Only authorized roles → require reason → record old/new quantity and user →
  create ADJUSTMENT transaction → audit.

No business workflow should require the user to edit MySQL manually.

D1. SUPPLIER-TO-PROCUREMENT CONTRACT

Target workflow:
  Inventory Risk
  → Demand/Reorder Calculation
  → Check Existing Open Purchase Orders
  → Identify Eligible Suppliers
  → Compare Supplier Availability/Lead Time/Price/Reliability
  → Recommend Supplier
  → Create Purchase Request
  → Manager Review/Approval
  → Notify Supplier
  → Supplier Response/Quotation
  → Compare Responses
  → Approve Supplier Offer
  → Convert to Purchase Order
  → Supplier Delivery
  → Stock Receipt
  → Inventory Update
  → Supplier Performance History Updated

The system must NOT automatically place financially binding orders without explicit approval.

Supplier Communication Levels:
  Level 1 — Manual: System recommends; business contacts supplier externally.
  Level 2 — Assisted Procurement: System creates purchase request; user reviews and sends it.
  Level 3 — Supplier Response: Supplier can respond with availability, quantity, price, delivery.
  Level 4 — Supplier Portal: Suppliers have authenticated accounts.
  Level 5 — Advanced Integration: API/EDI integrations.
  Do not jump directly to Level 5.

Purchase Request status flow:
  DRAFT → PENDING_APPROVAL → APPROVED → SENT_TO_SUPPLIER →
  SUPPLIER_RESPONDED → ACCEPTED → CONVERTED_TO_PO
  Terminal: REJECTED / CANCELLED / EXPIRED

E. AI DECISION PIPELINE

Historical Sales
→ Data Cleaning
→ Product-Level Time Series
→ Feature Generation
→ Model Training/Evaluation
→ Demand Forecast
→ Inventory State
→ Supplier Lead Time
→ Risk Calculation
→ Reorder Calculation
→ Recommendation Explanation
→ User Action
→ Purchase Order
→ Stock Receipt
→ New Historical Data

F. REORDER CALCULATION CONTRACT

Inputs: current stock, forecast demand, forecast horizon, supplier lead time,
        safety stock, open PO quantity, demand trend, min order qty, pack size, max capacity.

Outputs: current stock, forecast demand, lead-time demand, safety stock,
         incoming PO qty, projected stock, expected stockout date, recommended order qty,
         recommended order date, risk level, explanation/reason codes.

G. RISK CONTRACT

Levels: HEALTHY / WATCH / RISK / CRITICAL
Must be deterministic and explainable.
Risk considers projected inventory, forecast demand, safety stock, replenishment timing.

H. WHAT-IF CONTRACT

Simulation must NEVER modify real inventory.
Returns: baseline result, simulated result, changed metrics, reason for change.

I. API CONTRACT

/api/auth                     — authentication
/api/organizations            — multi-tenancy
/api/users                    — user management
/api/products                 — product CRUD
/api/categories               — category CRUD
/api/suppliers                — supplier CRUD
/api/customers                — customer CRUD
/api/orders                   — order management
/api/sales                    — sales reporting
/api/inventory                — inventory state
/api/transactions             — inventory transactions
/api/purchase-orders          — PO management
/api/purchase-requests        — procurement requests
/api/supplier-responses       — supplier quotations
/api/supplier-notifications   — outbound notifications
/api/predictions              — ML demand forecasts
/api/analytics                — analytics endpoints
/api/risks                    — inventory risk
/api/recommendations          — reorder recommendations
/api/alerts                   — business alerts
/api/simulations              — what-if simulator
/api/platform/stats           — anonymous aggregate stats

Every protected endpoint must determine authenticated user/org from server-side context, not client-supplied IDs.

J. ERROR CONTRACT

Return consistent structured errors: timestamp, HTTP status, stable error code,
human-readable message, request/correlation ID.
Never expose SQL queries, stack traces, secrets or credentials.

K. FRONTEND CONTRACT

Two separated experiences:
  Public: Home, feature explanation, how it works, security/privacy, demo, sign up, login
  Authenticated: Dashboard, Products, Categories, Suppliers, Purchase Requests,
                 Customers, Sales/Orders, Inventory, Purchase Orders, Forecasts,
                 Risks, Reorder Recommendations, Alerts, What-If Simulator,
                 Supplier Intelligence, Supplier Communication, Supplier Responses,
                 User/Business Settings

Frontend must show loading, empty, success and failure states for all important API operations.

L. REDIS/CACHE CONTRACT

Introduced in Phase 23 only after core workflows are stable.
Cache keys must include tenant identity for tenant-private data.
Every cache must have TTL, invalidation/update strategy, fallback to MySQL on miss.
System must continue functioning if Redis is unavailable for non-critical operations.

M. ML SERVICE CONTRACT

Python service must:
- accept well-defined prediction requests with validation
- use real historical features (after Phase 9)
- return prediction + metadata
- expose health status
- log model/version information
- handle insufficient-history products gracefully

N. CONFIGURATION CONTRACT

Configurable via environment variables or secure config:
MySQL URL/credentials, Redis URL, Python ML service URL,
frontend API base URL, auth config, CORS origins, app profile, logging.
Never commit secrets.

O. OBSERVABILITY CONTRACT

Production must provide: application logs, request/correlation IDs, health endpoints,
ML/DB/Redis health, basic latency/error monitoring, audit logs for business actions.

P. DATA PRIVACY CONTRACT

Tenant data is private by default. Never expose on public website:
business revenue, customer records, private products/inventory, supplier contracts,
individual sales, PII.
Platform statistics must be aggregate/anonymized only.

Q. PRODUCTION READINESS GATE

Do NOT present to external businesses as production-ready until:
tenant isolation tested, auth/authorization tested, secrets externalized,
inventory workflows transaction-safe, real ML data used, backups planned,
HTTPS enabled, critical APIs tested, logs/health checks exist,
Redis failures don't corrupt business data, no production workflow uses mock values.

================================================================================
PHASE STATUS TRACKER
================================================================================

Phase 8  — Complete AI User Experience         — STATUS: DONE (2026-09-02)
Phase 9  — Real ML Data Pipeline               — STATUS: NEXT
Phase 10 — Production-Grade Business Data Model — STATUS: DONE (2026-09-02)
Phase 11 — Real User Accounts + RBAC           — STATUS: DONE (2026-09-05)
Phase 12 — Real Sales + Inventory Workflow      — STATUS: DONE (2026-09-05)
Phase 13 — Intelligent Reorder Engine          — STATUS: PENDING
Phase 14 — Purchase Order Management           — STATUS: PENDING
Phase 15 — Supplier Intelligence               — STATUS: PENDING
Phase 16 — Purchase Request + Supplier Comm.   — STATUS: PENDING
Phase 17 — Supplier Response + Quotation Mgmt  — STATUS: PENDING
Phase 18 — Supplier Portal                     — STATUS: PENDING (optional)
Phase 19 — Real-Time Business Alerts           — STATUS: PENDING
Phase 20 — What-If Inventory Simulator         — STATUS: PENDING
Phase 21 — Operational Dashboard               — STATUS: PENDING
Phase 22 — Auditability + Data Quality         — STATUS: PENDING
Phase 23 — Performance + Backend Hardening + Redis — STATUS: PENDING
Phase 24 — Security Hardening                  — STATUS: PENDING
Phase 25 — Testing                             — STATUS: PENDING
Phase 26 — Docker + Deployment                 — STATUS: PENDING
Phase 27 — Public Website + SaaS Experience    — STATUS: PENDING
Phase 28 — Platform-Wide Live Statistics       — STATUS: PENDING
Phase 29 — Real Business Pilot                 — STATUS: PENDING
Phase 30 — Production Validation               — STATUS: PENDING
Phase 31 — Advanced Business Intelligence      — STATUS: PENDING (optional)

================================================================================
PHASE 8 — COMPLETE THE AI USER EXPERIENCE
================================================================================

STATUS: DONE (2026-09-02)

Goal: Wire existing GET /api/predictions/demand/{productId} into React dashboard.

Completed:
- AI Prediction panel added to AnalyticsView.jsx
- Shows predicted demand, daily rate, forecast period with purple ML-themed cards
- Loading and error states implemented
- Full flow verified: React → Spring Boot → Python ML → Spring Boot → React

================================================================================
PHASE 9 — REAL ML DATA PIPELINE
================================================================================

STATUS: NEXT — Implementation starting now

Goal: Remove mocked ML inference. Replace mocked lag_1_sales=2.0 and ma_7=2.5
      with actual historical sales data queried from MySQL at inference time.

Problem: app.py currently uses hardcoded values for inference features.
         train.py already uses real DB data for training (this is correct).
         The gap is ONLY in inference (app.py).

Tasks:
1. In app.py predict_demand(), query MySQL for the requested product_id.
   - Get total sales for yesterday (lag_1_sales).
   - Get average daily sales over the last 7 days (7_day_ma).
   - If no sales exist for the product, fall back to 0.0 safely.
2. Feed these real features into model.predict() instead of hardcoded values.
3. Handle edge cases: product not found, no sales history, DB connection failure.
4. Keep pymysql (already in requirements.txt from train.py).
5. Kill and restart the Flask service after the change.
6. Verify by calling GET /api/predictions/demand/1 and checking the response.

Acceptance Criteria:
- For a product with real sales history, lag_1_sales and 7_day_ma are computed
  from actual MySQL inventory_transactions or order_items data.
- No hardcoded "2.0" or "2.5" values remain in the inference path.
- Edge case (no history) returns a valid prediction with 0-based features.
- Flask service handles DB connection failures gracefully (returns 500 with message).

================================================================================
PHASE 10 — PRODUCTION-GRADE BUSINESS DATA MODEL
================================================================================

STATUS: DONE (2026-09-02)

Goal: Introduce organizations table. Every tenant-owned record tied to org_id.

Critical: Business A must NEVER query or modify Business B's data.

Acceptance Criteria:
- At least two test organizations created and data isolation verified.

Completed:
- Created `migration_phase10.sql` (added `organizations` table, seeded 2 orgs, added `org_id` to `users` and `products` without data loss).
- Wired `AuthInterceptor` to pass `authenticatedUser` to controllers.
- Updated `ProductController` and `ProductDao` to enforce tenant isolation using `org_id` from the auth token.
- Verified: `admin` (org 1) sees 6 products; `rival_admin` (org 2) sees 0 products.

================================================================================
PHASE 11 — REAL USER ACCOUNTS + RBAC
================================================================================

STATUS: DONE (2026-09-05)

Roles: OWNER / MANAGER / STAFF
Organization-aware authorization on every protected API.
Prevent privilege escalation.

Completed:
- Renamed User.Role.ADMIN to OWNER. Ran migration_phase11.sql to update DB.
- Updated AuthService.hasPermission() with API_* permission strings for all endpoints.
- Enforced RBAC in ProductController (POST/PUT/DELETE require OWNER or MANAGER; GET is open to all roles).
- Enforced RBAC in OrderController (GET /api/orders restricted to OWNER+MANAGER).
- Enforced RBAC in AnalyticsController (all endpoints require OWNER or MANAGER).
- Enforced RBAC in PredictionController (requires OWNER or MANAGER).
- Fixed ConsoleApp.java prompts to reflect OWNER role.
- Verified: 7/7 RBAC tests passed. STAFF correctly receives 403 on protected endpoints.

================================================================================
PHASE 12 — REAL SALES + INVENTORY WORKFLOW
================================================================================

STATUS: PENDING

Every inventory change must have an auditable transaction history.
Core workflows: Sale, Stock Receipt, Return, Stock Adjustment.

================================================================================
PHASE 13 — INTELLIGENT REORDER ENGINE
================================================================================

STATUS: PENDING

Turn prediction + risk into an actionable business decision.
Output: risk level, recommended qty, recommended order date, expected stockout date, reason.

Example output:
  Product: Wireless Mouse
  Current stock: 42, Predicted demand: 180, Lead time: 5 days, Safety stock: 30
  → Order 168 units within 2 days.
  Reason: Projected demand during replenishment window exceeds available inventory and safety stock.

================================================================================
PHASE 14 — PURCHASE ORDER MANAGEMENT
================================================================================

STATUS: PENDING

Workflow: DRAFT → SUBMITTED → CONFIRMED → SHIPPED → RECEIVED → COMPLETED
Receiving a PO must update inventory and create inventory transactions.

================================================================================
PHASE 15 — SUPPLIER INTELLIGENCE
================================================================================

STATUS: PENDING

Track: average/actual lead time, on-time delivery %, delay frequency,
       total purchase value, order count, reliability score.

================================================================================
PHASE 16 — PURCHASE REQUEST + SUPPLIER COMMUNICATION
================================================================================

STATUS: PENDING

Level 2 workflow: internal purchase request → manager approval → supplier notification.
Do NOT automatically place financially binding orders in first version.

================================================================================
PHASE 17 — SUPPLIER RESPONSE + QUOTATION MANAGEMENT
================================================================================

STATUS: PENDING

Allow suppliers to confirm availability, quote price, delivery date.
Buyer can compare responses and accept/reject before creating PO.

================================================================================
PHASE 18 — SUPPLIER PORTAL (OPTIONAL BUT PLANNED)
================================================================================

STATUS: PENDING

Suppliers get authenticated access to view/respond to their own purchase requests only.
Start only after buyer-side procurement workflow is stable.

================================================================================
PHASE 19 — REAL-TIME BUSINESS ALERTS
================================================================================

STATUS: PENDING

Alert types: critical stock risk, expected stockout, low stock, demand spike,
             slow-moving product, dead stock, supplier delay, PO overdue.
Start with in-app alerts. Email/SMS only after real provider is configured.

================================================================================
PHASE 20 — WHAT-IF INVENTORY SIMULATOR
================================================================================

STATUS: PENDING

Turn existing simulation endpoint into full decision tool.
Compare CURRENT SCENARIO vs SIMULATED SCENARIO with explanation of why it changed.
Must NEVER modify real inventory.

================================================================================
PHASE 21 — OPERATIONAL DASHBOARD
================================================================================

STATUS: PENDING

Top KPIs: inventory value, sales today, revenue, products at risk,
          expected stockouts, pending POs, supplier delays, recommended purchase value.
Prioritize decisions over decorative charts.

================================================================================
PHASE 22 — AUDITABILITY + DATA QUALITY
================================================================================

STATUS: PENDING

Track who changed stock, who created/approved POs, what changed and when.
Add validation, duplicate prevention, pagination, DB-side search/filtering.

================================================================================
PHASE 23 — PERFORMANCE + BACKEND HARDENING + REDIS
================================================================================

STATUS: PENDING

Tasks: consistent DI, connection pooling, proper indexes, DB-side filtering,
       pagination, optimized analytics queries, proper error handling, logging.

Redis (only after core workflows stable):
- Cache keys must include org ID for tenant data.
- Every cache must have TTL, invalidation strategy, MySQL fallback.
- Redis outage must never corrupt business data.

================================================================================
PHASE 24 — SECURITY HARDENING
================================================================================

STATUS: PENDING

Secure password hashing, token/session handling, authorization on every endpoint,
tenant isolation, input validation, PreparedStatement SQL injection protection,
CORS restrictions, secrets in env vars, rate limiting, audit logs, HTTPS.
Security must be TESTED, not just configured.

================================================================================
PHASE 25 — TESTING
================================================================================

STATUS: PENDING

Backend: unit, service, DAO, API integration, auth, authorization,
         tenant isolation, transaction/rollback tests.
ML: feature pipeline, prediction, model evaluation, edge cases.
Frontend: critical component tests, API error handling, auth flow, role-based UI.

================================================================================
PHASE 26 — DOCKER + DEPLOYMENT
================================================================================

STATUS: PENDING

Containerize: React, Spring Boot, Python ML, MySQL (local/dev only).
Docker Compose for local development.
Production: managed DB infrastructure, env vars, health checks, logging, backups.

================================================================================
PHASE 27 — PUBLIC WEBSITE + SaaS EXPERIENCE
================================================================================

STATUS: PENDING

Separate public landing page: product explanation, AI forecasting, risk detection,
reorder recommendations, what-if simulator, security/privacy, demo, sign up, login.
Positioning: AI-powered inventory decisions for retailers, wholesalers and growing businesses.

================================================================================
PHASE 28 — PLATFORM-WIDE LIVE STATISTICS
================================================================================

STATUS: PENDING

Anonymized aggregate metrics only. NEVER expose individual business data or PII.

================================================================================
PHASE 29 — REAL BUSINESS PILOT
================================================================================

STATUS: PENDING

Start with 1–3 real businesses (local retailer, grocery shop, etc.).
Observe real workflow. Use feedback to prioritize features.

================================================================================
PHASE 30 — PRODUCTION VALIDATION
================================================================================

STATUS: PENDING

Measure: forecast accuracy, stockout reduction, overstock reduction,
         recommendation acceptance, daily/weekly active users, API latency, error rate.

================================================================================
PHASE 31 — ADVANCED BUSINESS INTELLIGENCE (OPTIONAL)
================================================================================

STATUS: PENDING — Only after core product is stable.

ABC analysis, product segmentation, seasonal forecasting, demand anomaly detection,
promotion impact analysis, supplier optimization, multi-warehouse optimization.
These are NOT priorities before the core workflow works.

================================================================================
FINAL PRODUCT ARCHITECTURE
================================================================================

Users
↓
Public Website / React SaaS App
↓
Authentication + RBAC + Organization Context
↓
Spring Boot REST API
↓
Business Services (Raw JDBC / MySQL)
↓
Sales + Inventory + Suppliers + Purchase Orders + Purchase Requests
↓
Analytics
↓
Python ML Service
↓
Demand Forecast → Risk Detection → Reorder Recommendation
↓
Purchase Order → Stock Receipt → New Historical Data → Improved Forecasting

================================================================================
FINAL USER JOURNEY
================================================================================

1. Business owner signs up and creates business.
2. Adds employees, products, suppliers.
3. Imports or records historical sales.
4. Starts recording daily sales.
5. Records incoming stock.
6. Dashboard analyzes inventory.
7. ML predicts demand from real data.
8. Risk engine detects possible stockouts.
9. Reorder engine recommends quantity/date.
10. Manager reviews recommendation.
11. Manager creates purchase request.
12. Request approved, sent to supplier.
13. Supplier responds with availability/quote.
14. Manager creates purchase order.
15. Supplier delivers. Staff receives stock.
16. Inventory updates, transactions recorded.
17. New data enters historical dataset.
18. Alerts and forecasts update.
19. Business keeps using the platform every day.

================================================================================
DEFINITION OF DONE
================================================================================

The project is considered a REAL-WORLD MVP only when a real business can:

- Create an account and organization
- Add users, products, suppliers
- Record sales and receive stock
- View inventory and analytics
- Get demand predictions from real data
- See inventory risk
- Receive reorder recommendations
- Create and manage purchase orders
- Run what-if scenarios
- See alerts
- Have its data isolated from other businesses
- Use the application securely over the internet

The final goal is NOT maximum feature count.

The final goal is:
A real business can use the system every day without manually editing the database,
and the system continuously turns their operational data into useful inventory decisions.

================================================================================
SESSION LOG
================================================================================

| Date       | What Was Done                                                             |
|------------|---------------------------------------------------------------------------|
| 2026-08-26 | Phase 1-3 complete (console CLI). Phase 4 REST API scaffolded.           |
| 2026-08-27 | Phase 5 React/Vite Frontend, DB credentials moved, orders endpoint.       |
| 2026-08-27 | Phase 6 Backend Security: SHA-256 hashing, API Auth Guard. Pushed.        |
| 2026-08-31 | Phase 5 AI Demand Prediction: Python ML service, Flask API, Spring Boot.  |
| 2026-09-02 | Phase 7 Inventory Risk Detection complete. Phase 8 React AI panel wired.  |
| 2026-09-02 | Fixed InventoryRiskReport import compile error. Backend running on 8080.  |
| 2026-09-02 | SMART_INVENTORY_MASTER_ROADMAP.md created as master source of truth.      |
| 2026-09-02 | Roadmap updated with full 28-phase plan + contracts + supplier workflow.   |
