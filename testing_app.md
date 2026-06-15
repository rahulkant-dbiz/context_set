# Transport ERP — Application Context

## Overview

A web-based ERP system for transportation and logistics companies. Manages fleet, drivers, routes, shipments, customers, and billing from a single dashboard. Targets dispatchers, fleet managers, accountants, and drivers.

---

## User Roles

| Role | Permissions |
|---|---|
| **Admin** | Full access — users, settings, all modules |
| **Dispatcher** | Routes, shipments, fleet status, driver assignments |
| **Driver** | Own assignments, delivery status updates |
| **Accountant** | Invoices, billing, financial reports |
| **Viewer** | Read-only access to dashboard and reports |

---

## Pages

### Login (`/login`)
- Email + password form
- "Remember me" option
- Forgot password flow
- Redirects to Dashboard on success
- Shows error on invalid credentials

### Logout
- Clears session and tokens
- Redirects to `/login`
- Available from the user menu in the top navigation bar

---

### Dashboard (`/dashboard`)
The landing page after login. Provides a real-time operational overview.

**Key widgets:**
- Fleet status — total / active / in maintenance / idle vehicles
- Shipment summary — in transit / delivered today / pending / delayed
- Revenue this month vs. last month
- Fuel cost tracker
- On-time delivery rate (%)
- Live map with active vehicle positions
- Recent alerts and notifications feed

---

### Fleet Management (`/fleet`)
Manage the vehicle inventory.

**Features:**
- Vehicle list with status badges (Active / Idle / Maintenance / Retired)
- Add / edit / deactivate vehicles
- Per-vehicle detail: make, model, year, plate, capacity, assigned driver, GPS tracker ID
- Maintenance schedule and service history log
- Fuel consumption records per vehicle
- Export to CSV / PDF

---

### Route Planning (`/routes`)
Create and manage delivery routes.

**Features:**
- Route list with origin, destination, estimated distance, and duration
- Map-based route builder (drag-and-drop waypoints)
- Assign vehicles and drivers to routes
- Recurring route templates
- Route optimization suggestions
- Historical route performance (avg. time, delays, cost per km)

---

### Driver Management (`/drivers`)
Manage driver profiles and compliance.

**Features:**
- Driver list with status (Available / On Route / Off Duty / On Leave)
- Profile: license number, expiry, contact details, assigned vehicle
- License and certification expiry alerts
- Trip history and performance metrics (on-time %, incidents)
- Hours of service tracking
- Document uploads (license, insurance, medical)

---

### Shipments (`/shipments`)
Track all freight and delivery orders.

**Features:**
- Shipment list with filtering by status, date, customer, driver
- Status flow: Pending → Assigned → In Transit → Delivered / Failed
- Per-shipment detail: origin, destination, cargo type, weight, volume, customer
- Real-time GPS tracking link
- Proof of delivery (photo / signature upload)
- Incident and damage reporting
- Bulk status updates

---

### Customers (`/customers`)
Manage client accounts.

**Features:**
- Customer list with contact details and account status
- Per-customer shipment history
- Credit terms and billing preferences
- Contract documents
- Performance SLA tracking (delivery times, issue rate)

---

### Invoices & Billing (`/invoices`)
Handle financial transactions.

**Features:**
- Invoice list with status (Draft / Sent / Paid / Overdue)
- Auto-generate invoices from completed shipments
- Line items: transport fee, fuel surcharge, handling, taxes
- PDF export and email sending
- Payment recording (partial and full)
- Overdue reminders
- Revenue summary by customer / period

---

### Reports & Analytics (`/reports`)
Business intelligence and operational reporting.

**Report types:**
- Fleet utilization (active hours, idle time, maintenance downtime)
- Driver performance (trips completed, on-time %, incidents)
- Shipment volume by route / customer / period
- Revenue and cost breakdown (P&L per route)
- Fuel consumption and cost trends
- On-time delivery rate over time

**Export formats:** PDF, CSV, Excel

---

### Settings (`/settings`)
System configuration (Admin only).

**Sections:**
- Company profile (name, logo, address, tax ID)
- User management (invite, edit roles, deactivate)
- Notification preferences (email, SMS, in-app alerts)
- Integrations (GPS provider, payment gateway, accounting software)
- Audit log (who changed what and when)
- Billing plan and subscription

---

## Navigation Structure

```
Sidebar (collapsed on mobile)
├── Dashboard
├── Fleet
├── Routes
├── Drivers
├── Shipments
├── Customers
├── Invoices
├── Reports
└── Settings          ← Admin only

Top bar
├── Page title + breadcrumb
├── Notification bell (unread count badge)
├── User avatar → dropdown
│   ├── Profile
│   ├── My Assignments  ← Driver role only
│   └── Logout
```

---

## Auth Flow

```
User visits any protected route
        ↓
No valid session → redirect to /login
        ↓
Submit credentials → POST /api/auth/login
        ↓
Success → store session token → redirect to /dashboard
Failure → show inline error message
        ↓
Logout → DELETE /api/auth/session → redirect to /login
```

Session token is stored in an HTTP-only cookie. Refresh tokens extend sessions up to 8 hours of inactivity.

---

## Key Data Entities

| Entity | Key Fields |
|---|---|
| User | id, name, email, role, avatarUrl |
| Vehicle | id, plate, make, model, status, assignedDriverId, gpsTrackerId |
| Driver | id, name, licenseNumber, licenseExpiry, status, assignedVehicleId |
| Route | id, origin, destination, waypoints, distanceKm, estimatedMinutes |
| Shipment | id, routeId, driverId, vehicleId, customerId, status, cargo, createdAt |
| Customer | id, name, email, phone, billingAddress, creditTerms |
| Invoice | id, customerId, shipmentIds, status, totalAmount, dueDate |

---

## Notification Types

| Type | Trigger |
|---|---|
| Warning | License/certification expiring within 30 days |
| Error | Shipment delayed beyond SLA threshold |
| Info | New shipment assigned to driver |
| Success | Invoice paid |
| Warning | Vehicle due for maintenance |

---

## Recent Changes

### Mock Authentication System Implementation (June 2026)
**PR:** [#10 - Create auth setup with login and logout pages](https://github.com/rahulkant-dbiz/testing_app/pull/10)

Implemented a complete mock authentication system for development and demo purposes:

**Features Added:**
- Login page at `/login` with email/password form styled for Transport ERP branding
- Mock API endpoints (`/api/auth/login`, `/api/auth/logout`) with test credentials
- Dashboard landing page at `/dashboard` with user information and logout functionality
- Session management using localStorage (development only)
- Reusable Input component for forms

**Files Created:**
- `app/login/page.tsx` - Login page with Transport ERP themed styling
- `app/dashboard/page.tsx` - Dashboard with placeholder widgets
- `app/api/auth/login/route.ts` - Mock login API
- `app/api/auth/logout/route.ts` - Mock logout API
- `components/Input.tsx` - Reusable form input component
- `lib/auth.ts` - Session management utilities
- Test files for all components

**Test Credentials:**
- Admin: `admin@transport.com` / `admin123`
- Dispatcher: `dispatcher@transport.com` / `dispatch123`
- Driver: `driver@transport.com` / `driver123`

**Important Notes:**
- This is a mock implementation for development/demo only
- All auth files include security warnings documenting limitations
- Uses localStorage for session storage (not production-safe)
- No password hashing, rate limiting, or CSRF protection
- Production implementation will require proper security measures
