# FleetFlow — Fleet Management & Logistics Tracking Platform

[![FastAPI](https://img.shields.io/badge/FastAPI-0.110.0-009688.svg?style=flat&logo=fastapi)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18.2-61DAFB.svg?style=flat&logo=react)](https://react.dev)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-38B2AC.svg?style=flat&logo=tailwind-css)](https://tailwindcss.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg?style=flat&logo=docker)](https://www.docker.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791.svg?style=flat&logo=postgresql)](https://www.postgresql.org)

FleetFlow is a production-grade, centralized fleet management and logistics tracking platform engineered to help commercial logistics enterprises monitor vehicles in real time, manage drivers, calculate traffic-aware optimized transit routes, enforce preventive vehicle maintenance schedules, and track cargo consignments from booking through final delivery.

---

## 🌟 Key Functional Modules (Aligned with System Specification)

### 1. User Management & Multi-Role RBAC
- **Authentication**: Secure JWT access tokens with PBKDF2/SHA-256 cryptographic password hashing.
- **Role-Based Access Control (RBAC)**:
  - **Administrator**: Full platform administration, system configuration, audit logs.
  - **Fleet Manager**: Fleet registry, driver assignment, vehicle telemetry, and route planning.
  - **Dispatcher**: Consignment booking, trip dispatching, milestone updates, dynamic rerouting.
  - **Driver**: Mobile-friendly manifest views, attendance logs, vehicle inspection reports.
- **Account Profiles**: Profile editing, secure credential rotation, department assignment.

### 2. Fleet Management Module
- **Vehicle Registry**: Comprehensive profiles tracking Vehicle ID, Registration Plate (e.g. AP39FF1024, TS09JK3312), Vehicle Type (Heavy Truck, Express Van, Reefer, Mini Carrier), Payload Capacity (Tons), Fuel Type (Diesel, EV, CNG, Hybrid).
- **Fleet Telematics & Monitoring**: Real-time odometer logs, fuel/battery level gauges, engine temperature sensors, and vehicle availability status (*Available*, *On Trip*, *Maintenance*, *Inactive*).
- **Driver Allocation**: 1-click driver-to-vehicle assignment and release.

### 3. Real-Time Shipment & Consignment Tracking
- **Lifecycle Progression**: *Created &rarr; Assigned &rarr; In Transit &rarr; Delayed / Delivered / Cancelled*.
- **Dynamic Progress**: 0% to 100% completion bar with automated corridor ETA calculations.
- **Milestone Audit History**: Complete chronological log of location scans, toll plaza waypoints, and driver clearance notes.

### 4. Route Optimization Engine
- **Multi-Strategy Routing**:
  - ⚡ **Fastest Route**: Prioritizes 4-lane access-controlled national expressways.
  - 📏 **Shortest Route**: Minimizes absolute geographical distance.
  - ⛽ **Fuel Efficient Route**: Optimizes throttle profile and steady cruising speeds to minimize consumption.
  - 🛡️ **Traffic Avoidance**: AI-assisted bypass around congested urban bottlenecks.
- **Dynamic Recalculation**: One-click rerouting around active traffic incidents with instant notification broadcasts.

### 5. Vehicle Maintenance & Health Module
- **5 Specification Categories**:
  1. Oil Change
  2. Tire Replacement
  3. Engine Service
  4. Brake Service
  5. General Inspection
- **Preventive Upkeep Lifecycle**: *Scheduled &rarr; Due Soon &rarr; Overdue (Critical) &rarr; Completed*.
- **Fleet Health Scorecard**: Overall operational readiness score with certified technician cost sign-offs.

### 6. Driver Personnel & Safety Management
- **Driver Dossiers**: Commercial license validation (HTV, Goods Vehicle, Multi-Axle), contact records, total distance driven, completed trip volume.
- **Performance Telematics**: Safety indices, on-time arrival punctuality scores, and verified attendance percentages.

### 7. Analytics & Executive Dashboards
- **Fleet Analytics**: Active fleet ratios, live utilization index, idle loss analytics.
- **Fuel Intelligence**: Monthly fuel burn trends (liters and INR expenditure), vehicle category efficiency (km/L).
- **Driver Leaderboards**: Top-ranked operators categorized by safety and fuel conservation.
- **Route Efficiency Index**: Transit corridor performance ratings.

### 8. Multi-Channel Notification Center
- **Alert Channels**: In-App notification drawer, simulated Email, SMS, and Push alerts.
- **Categories**: Critical maintenance overdue alerts, route changes, delay notices, and geofence events.
- **Interactive Simulator**: Built-in test trigger to broadcast simulated IoT telematics alerts on demand.

### 9. Reports & Multi-Format Data Export
- **Export Formats**: CSV, Microsoft Excel (`.xlsx`), formatted printable HTML/PDF, and structured JSON.
- **Report Types**: Fleet Utilization, Fuel Consumption, Driver Performance, Delivery Manifests, and Maintenance Logs.

---

## 🏗️ System Architecture

```
[ User Interface (Web / Mobile) ]
  ├── React 18 + Vite + Tailwind CSS
  ├── Leaflet + OpenStreetMap & Vector GIS Map Engine
  └── Recharts Interactive Telematics Dashboards
             │
             ▼
[ API Gateway & Security Layer (FastAPI) ]
  ├── HTTPBearer JWT Authentication & RBAC Filter
  ├── CORS & Rate-Limiting Protection
  └── WebSocket Real-Time Telematics Broadcaster (/ws/telematics)
             │
             ▼
[ Core Microservices & Business Logic ]
  ├── User & Auth Service
  ├── Fleet & Telematics Engine
  ├── Driver Management Service
  ├── Shipment & Milestone Tracker
  ├── Route Optimization Engine (Dijkstra/Haversine)
  ├── Maintenance & Health Scheduler
  └── Analytics & Reporting Engine
             │
             ▼
[ Persistence & Data Layer ]
  ├── Operational Database: PostgreSQL 16 (or zero-config SQLite fallback)
  ├── Cache & Queues: Redis 7
  └── Export Engine: CSV, Excel & PDF Generator
```

---

## 🚀 Quick Start Guide

### Option 1: Run with Docker Compose (Recommended)
Make sure Docker Desktop is installed and running:
```bash
# Clone or navigate to the project directory
cd FleetFlow_Professional

# Launch all containers (PostgreSQL, Redis, Backend, Frontend)
docker compose up --build
```
- **Web Frontend**: [http://localhost:5173](http://localhost:5173)
- **FastAPI REST API**: [http://localhost:8000](http://localhost:8000)
- **Interactive Swagger Docs**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **Redoc Documentation**: [http://localhost:8000/redoc](http://localhost:8000/redoc)

---

### Option 2: Run Locally (Bare-Metal Development)

#### 1. Backend (FastAPI + Python):
```bash
cd backend
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
*(By default, the backend will auto-create and seed `fleetflow.db` SQLite database with enterprise test data! No database configuration required.)*

#### 2. Frontend (React + Vite):
```bash
cd frontend
npm install
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🔑 Demo Login Credentials

FleetFlow comes pre-seeded with accounts for all roles:

| Role | Email | Password | Permissions Scope |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@fleetflow.com` | `admin123` | Full administrative control & system access |
| **Fleet Manager** | `manager@fleetflow.com` | `manager123` | Vehicles, maintenance, routes & driver assignment |
| **Dispatcher** | `dispatcher@fleetflow.com` | `dispatcher123` | Consignment booking, trip tracking & live routing |
| **Driver** | `driver@fleetflow.com` | `driver123` | Trip manifest view, attendance & vehicle health |

*(You can also quickly switch between roles at any time using the Role Switcher in the top navigation bar!)*

---

## 🧪 Automated Testing

FleetFlow includes a comprehensive automated test suite testing health endpoints, JWT authentication, vehicle retrieval, route optimization algorithms, and maintenance categories:

```bash
cd backend
pytest -v
```

---

## 📄 License & Confidentiality
Developed for commercial logistics fleet operations. All rights reserved &copy; 2026 FleetFlow Technologies.
