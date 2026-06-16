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

### Authentication System Implementation (June 2026)
**PR:** https://github.com/rahulkant-dbiz/testing_app/pull/13

Implemented complete authentication system with login and logout functionality:

**Files Added:**
- `lib/auth.ts` - Mock authentication utilities with session management
- `lib/auth-context.tsx` - React Context for global auth state
- `app/api/auth/login/route.ts` - Login API endpoint with input validation
- `app/api/auth/logout/route.ts` - Logout API endpoint
- `app/api/auth/session/route.ts` - Session validation endpoint
- `app/login/page.tsx` - Login page with gradient UI and form validation
- `app/dashboard/page.tsx` - Protected dashboard with user info and stats widgets
- `components/UserMenu.tsx` - User dropdown menu with avatar and logout
- `middleware.ts` - Route protection middleware

**Files Modified:**
- `app/layout.tsx` - Added AuthProvider wrapper
- `app/page.tsx` - Redirect logic for authenticated/unauthenticated users
- `app/globals.css` - Replaced Tailwind CSS with plain CSS (due to v4 installation issues)

**Key Features:**
- Mock authentication with single admin user (admin@example.com / admin123)
- Session management using localStorage (mock implementation)
- Login page with modern gradient design, remember me checkbox
- Dashboard with Fleet Status, Shipments, Revenue, and On-time Rate widgets
- User menu with avatar, role display, and logout functionality
- Route protection with automatic redirects
- Input validation with trim() to prevent whitespace-only inputs
- Demo credentials hidden in production builds

**Testing:**
- 11 auth API tests passing (validateCredentials, createSession, validateSession, deleteSession)
- Build successful with Next.js 16.2.7

**Security Note:** This is a mock implementation for development. Production requires HTTP-only cookies, crypto-secure tokens, database-backed sessions, password hashing, rate limiting, and CSRF protection.
