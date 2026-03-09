# Hotel-Management-System-Using-React

> A full-stack, role-based hotel management web application enabling Admin and Receptionist staff to manage hotel operations through a modern, cinematic dark-themed interface backed by a live cloud database.

---

## 📑 Table of Contents

1. [Project Overview](#project-overview)
2. [Tech Stack & Tools](#tech-stack--tools)
3. [Programming Languages](#programming-languages)
4. [Frameworks & Libraries](#frameworks--libraries)
5. [Database & Backend Architecture](#database--backend-architecture)
6. [Project Structure](#project-structure)
7. [UI & Design System](#ui--design-system)
8. [Website Flow](#website-flow)
9. [Authentication System](#authentication-system)
10. [Admin Panel — Features](#admin-panel--features)
11. [Receptionist Panel — Features](#receptionist-panel--features)
12. [Component Breakdown](#component-breakdown)
13. [API Endpoints](#api-endpoints)
14. [Data Models](#data-models)
15. [Animations & UX](#animations--ux)
16. [How to Run Locally](#how-to-run-locally)

---

## 📌 Project Overview

The **Hotel Management System** is a web-based application designed to streamline the day-to-day operations of a hotel. It provides two role-based portals:

- **Admin Portal** — for managing hotel resources (rooms, staff, managers, drivers)
- **Receptionist Portal** — for managing customer operations (check-in, check-out, room allocation, pickup services)

The application is built as a **Single Page Application (SPA)** with client-side routing, a Supabase cloud database for persistence, and a REST API layer hosted on Supabase Edge Functions.

---

## 🛠️ Tech Stack & Tools

| Category | Technology |
|---|---|
| Frontend Framework | React 18 |
| Build Tool | Vite |
| Language | TypeScript / TSX |
| Styling | Tailwind CSS |
| UI Components | shadcn/ui + Radix UI |
| Icons | Lucide React |
| Animations | Motion (Framer Motion) |
| Backend/API | Hono (on Deno runtime) |
| Database | Supabase (PostgreSQL) |
| ORM/DB Client | Supabase JS SDK |
| Hosting (API) | Supabase Edge Functions |
| Notifications | Sonner (toast library) |
| Forms | React Hook Form |
| Charting | Recharts |
| Date Picker | React Day Picker |
| Carousel | Embla Carousel React |
| Package Manager | npm |

---

## 💻 Programming Languages

### TypeScript (Primary)
Every file in this project is written in **TypeScript** (`.ts`) or **TypeScript with JSX** (`.tsx`). TypeScript provides:
- Static type checking across all components and props
- Interface definitions for component props (e.g., `AdminDashboardProps`, `AddCustomerProps`)
- Type-safe API response handling
- Better IDE autocomplete and refactoring support

### TSX (TypeScript + JSX)
All React components use `.tsx` extension, enabling type-checked JSX rendering throughout the component tree.

---

## 📦 Frameworks & Libraries

### React 18
The entire frontend is built on **React 18**, using:
- **Functional components** exclusively — no class components
- **`useState`** for local component state management
- **`useEffect`** for data fetching on component mount
- **`props` drilling** for parent-to-child communication (e.g., `onBack`, `onLogout` callbacks)

### Vite
**Vite** serves as the build tool and dev server with the `@vitejs/plugin-react-swc` plugin for fast TypeScript/JSX compilation using the SWC compiler.

### Tailwind CSS
All styling is done via **Tailwind CSS utility classes** directly in JSX. Custom brand colors are applied inline with `style` props where needed (e.g., `#E50914` red, `#00E5FF` cyan). No separate CSS files are used beyond a `globals.css` for base resets.

### shadcn/ui
A comprehensive set of pre-built, accessible UI components forms the foundation of the interface:
- `Button`, `Input`, `Label`, `Select`, `Textarea`
- `Table`, `TableHeader`, `TableBody`, `TableRow`, `TableCell`
- `Dialog`, `DialogContent`, `DialogHeader`
- `Tabs`, `TabsList`, `TabsTrigger`, `TabsContent`
- `Badge`, `Card`, `Separator`, `Tooltip`
- `Calendar`, `Popover` (for date pickers)
- `Accordion`, `Carousel`, `Sheet`, `Drawer`, `Skeleton`

### Radix UI
Every shadcn component is powered by **Radix UI** headless primitives under the hood, providing WAI-ARIA accessibility, keyboard navigation, and focus management out of the box.

### Motion (Framer Motion)
Imported as `motion/react`, it powers all interactive animations (see [Animations & UX](#animations--ux)).

### Hono
**Hono** is a lightweight, ultrafast web framework used to build the backend REST API. It runs inside a **Deno** runtime on Supabase Edge Functions, handling all CRUD routes for the hotel entities.

### Supabase JS SDK
Used within the Deno backend (`kv_store.tsx`) to interact with the PostgreSQL database. The `createClient` function from `@supabase/supabase-js` connects using environment variables (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`).

### Sonner
Provides elegant toast notification popups for success/error feedback on all form submissions and data operations.

---

## 🗄️ Database & Backend Architecture

### Database: Supabase (PostgreSQL)

The project uses a **key-value store pattern** on top of PostgreSQL. A single table stores all data:

```sql
CREATE TABLE kv_store_9913111a (
  key   TEXT NOT NULL PRIMARY KEY,
  value JSONB NOT NULL
);
```

All entities (managers, employees, rooms, drivers, customers) are stored as **JSONB values** with **prefixed string keys**:

| Entity | Key Pattern | Example Key |
|---|---|---|
| Manager | `manager:{uuid}` | `manager:a1b2c3d4-...` |
| Employee | `employee:{uuid}` | `employee:f5e6d7c8-...` |
| Room | `room:{uuid}` | `room:99aa11bb-...` |
| Driver | `driver:{uuid}` | `driver:cc22dd33-...` |
| Customer | `customer:{uuid}` | `customer:ee44ff55-...` |

### Backend: Supabase Edge Functions (Deno + Hono)

The backend is a **RESTful API** deployed as a Supabase Edge Function. It is structured as follows:

```
src/supabase/functions/server/
├── index.tsx       ← Hono app with all REST routes
└── kv_store.tsx    ← Database abstraction layer (set, get, del, getByPrefix, mset, mget, mdel)
```

**Base URL:** `https://{projectId}.supabase.co/functions/v1/make-server-9913111a`

All requests from the frontend include an `Authorization: Bearer {publicAnonKey}` header.

### KV Store Abstraction (`kv_store.tsx`)

Provides 7 database utility functions:

| Function | Description |
|---|---|
| `set(key, value)` | Upsert a record |
| `get(key)` | Fetch a single record |
| `del(key)` | Delete a single record |
| `mset(keys, values)` | Batch insert/update |
| `mget(keys)` | Batch fetch |
| `mdel(keys)` | Batch delete |
| `getByPrefix(prefix)` | Fetch all records matching a key prefix |

---

## 📁 Project Structure

```
hotel_project/
├── index.html                          ← Root HTML entry point
├── vite.config.ts                      ← Vite build configuration
├── package.json                        ← Dependencies & scripts
├── .npmrc                              ← npm config
└── src/
    ├── main.tsx                        ← ReactDOM render entry
    ├── App.tsx                         ← Root component (page router)
    ├── index.css                       ← Tailwind base import
    ├── styles/
    │   └── globals.css                 ← Global CSS resets
    ├── utils/
    │   └── supabase/
    │       └── info.tsx                ← Supabase project ID & anon key
    ├── supabase/
    │   └── functions/server/
    │       ├── index.tsx               ← Hono REST API (all routes)
    │       └── kv_store.tsx            ← DB utility functions
    ├── components/
    │   ├── HomePage.tsx                ← Public landing page
    │   ├── LoginPage.tsx               ← Login form (role-based)
    │   ├── AdminDashboard.tsx          ← Admin navigation hub
    │   ├── ReceptionistDashboard.tsx   ← Receptionist navigation hub
    │   ├── figma/
    │   │   └── ImageWithFallback.tsx   ← Image component with error fallback
    │   ├── admin/
    │   │   ├── AddManager.tsx          ← Add manager form
    │   │   ├── AddEmployee.tsx         ← Add employee form
    │   │   ├── AddRoom.tsx             ← Add room form
    │   │   ├── AddDriver.tsx           ← Add driver form
    │   │   └── ViewDatabase.tsx        ← Full DB viewer with edit/delete
    │   ├── receptionist/
    │   │   ├── AddCustomer.tsx         ← Customer check-in form
    │   │   ├── ListCustomers.tsx       ← Customer list view
    │   │   ├── ListRooms.tsx           ← Room list view
    │   │   ├── ListEmployees.tsx       ← Employee list view
    │   │   ├── ManagerInfo.tsx         ← Manager details view
    │   │   ├── UpdateCheckout.tsx      ← Customer checkout update
    │   │   ├── UpdateCustomerStatus.tsx← Room transfer for customer
    │   │   ├── UpdateRoomStatus.tsx    ← Manually update room availability
    │   │   └── AllocatePickup.tsx      ← Assign driver to customer
    │   └── ui/
    │       └── [40+ shadcn components] ← Accordion, Alert, Avatar, Badge,
    │                                      Button, Calendar, Card, Carousel,
    │                                      Chart, Checkbox, Command, Dialog,
    │                                      Drawer, Dropdown, Form, Input,
    │                                      Label, Menubar, Pagination,
    │                                      Popover, Progress, RadioGroup,
    │                                      ScrollArea, Select, Separator,
    │                                      Sheet, Sidebar, Skeleton, Slider,
    │                                      Sonner, Switch, Table, Tabs,
    │                                      Textarea, Toggle, Tooltip, etc.
    ├── guidelines/
    │   └── Guidelines.md               ← Project development guidelines
    └── Attributions.md                 ← Library & asset attributions
```

---

## 🎨 UI & Design System

### Visual Theme: Cinematic Dark
The entire application uses a dark, luxury-hotel-inspired aesthetic inspired by streaming platforms and high-end brand identity:

| Token | Value | Usage |
|---|---|---|
| Background | `#000000` | Full-page backgrounds |
| Surface Dark | `#141414` | Navbar, card base |
| Surface Light | `#2F2F2F` | Input fields, menu cards |
| Surface Hover | `#3F3F3F` | Card hover state |
| Accent Red | `#E50914` | Primary CTAs, borders, brand color |
| Accent Red Hover | `#F40612` | Hover state for red buttons |
| Accent Cyan | `#00E5FF` | Secondary highlights, receptionist theme |
| Accent Purple | `#BB00FF` | Tertiary feature color |
| Accent Gold | `#FFD700` | Quaternary feature color |
| Text Primary | `#FFFFFF` | Headings, body text |
| Text Muted | `#9CA3AF` (gray-400) | Subtitles, descriptions |

### Typography
- All headings use **uppercase tracking-tight** with bold weight
- Font is the system/browser default sans-serif, inheriting OS typography
- Heading hierarchy: `text-8xl` (hero) → `text-5xl` (page titles) → `text-3xl` (section titles) → `text-2xl` (card titles)

### Layout System
- **Max-width container**: `max-w-7xl mx-auto` with `px-8` padding
- **Responsive grid**: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6` for dashboard cards
- **Full viewport height** pages: `min-h-screen`
- **Sticky navbar** at top of each dashboard with brand logo + logout button

### Glow Effect Pattern
Dashboard menu cards use a signature hover glow:
```jsx
<div className="absolute inset-0 opacity-0 group-hover:opacity-100 transition-opacity">
  <div className="absolute inset-0 blur-2xl opacity-30" style={{ backgroundColor: item.color }} />
</div>
```
This creates a soft, colored ambient light effect behind cards on hover.

### Background Blur Orbs
The Login page features decorative ambient light blobs:
```jsx
<div className="absolute top-0 left-1/4 w-96 h-96 bg-[#E50914] opacity-20 blur-[120px]" />
<div className="absolute bottom-0 right-1/4 w-96 h-96 bg-[#00E5FF] opacity-10 blur-[120px]" />
```

---

## 🔄 Website Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                         HOME PAGE                               │
│   Hero section with hotel image, "Taj Groups" branding,        │
│   features grid, and "Get Started / Sign In" CTA button         │
└──────────────────────────┬──────────────────────────────────────┘
                           │ Click "Sign In"
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                        LOGIN PAGE                               │
│   Username + Password form                                       │
│   Demo credentials shown:                                        │
│   • Admin: admin / admin123                                      │
│   • Receptionist: receptionist / receptionist123                 │
└──────────┬──────────────────────────────┬───────────────────────┘
           │ Admin credentials             │ Receptionist credentials
           ▼                               ▼
┌──────────────────────┐       ┌──────────────────────────────────┐
│   ADMIN DASHBOARD    │       │      RECEPTIONIST DASHBOARD      │
│                      │       │                                   │
│  ┌─────────────────┐ │       │  ┌──────────────────────────┐    │
│  │ Add Manager     │ │       │  │ Add New Customer         │    │
│  │ Add Employee    │ │       │  │ List All Customers       │    │
│  │ Add Room        │ │       │  │ List All Rooms           │    │
│  │ Add Driver      │ │       │  │ List All Employees       │    │
│  │ View Database   │ │       │  │ See Manager Info         │    │
│  └─────────────────┘ │       │  │ Update Customer Checkout │    │
│                      │       │  │ Update Customer Status   │    │
│  Full CRUD on all    │       │  │ Update Room Status       │    │
│  hotel resources     │       │  │ Allocate Pickup          │    │
└──────────────────────┘       │  └──────────────────────────┘    │
                               └──────────────────────────────────┘
```

Each dashboard uses an **internal view state** (`currentView`) to render individual module components without changing the browser URL. Navigation is handled by React state, not a router library.

---

## 🔐 Authentication System

Authentication is handled client-side with hardcoded credentials stored in the `LoginPage` component:

```typescript
if (username === "admin" && password === "admin123") {
  onLogin("admin");           // → renders AdminDashboard
} else if (username === "receptionist" && password === "receptionist123") {
  onLogin("receptionist");    // → renders ReceptionistDashboard
} else {
  setError("Invalid username or password");
}
```

**Features:**
- Enter key support on both input fields (`onKeyPress` handler)
- Animated error message block with red border and alert icon
- Demo credentials shown visually at the bottom of the login card
- "Back to Home" button with left arrow navigation
- No JWT tokens or sessions — state lives in `App.tsx`'s `currentPage` useState

> **Note:** For production, this should be replaced with a proper authentication system (JWT, Supabase Auth, OAuth, etc.).

---

## 👑 Admin Panel — Features

### 1. Add Manager
Registers a new hotel manager with the following fields:
- Name, Phone Number, Email Address
- Department, Shift (Morning / Evening / Night)
- Experience (years)

Auto-generates a sequential Manager ID: `MGR0001`, `MGR0002`, etc.

### 2. Add Employee
Registers a new staff member with:
- Name, Phone Number, Email
- Role/Position, Department, Shift
- Date of Joining

Auto-generates Employee ID: `EMP0001`, `EMP0002`, etc.

### 3. Add Room
Configures a new hotel room with:
- Room Number
- Availability (Available / Occupied / Under Maintenance)
- Status (Clean / Dirty / Inspected)
- Price per night (digits only, validated)
- Bed Type (Single / Double / Queen / King / Twin)

### 4. Add Driver
Registers a hotel transport driver with:
- Name, Phone Number, License Number
- Vehicle Type, Vehicle Number
- Availability status

Auto-generates Driver ID: `DRV0001`, `DRV0002`, etc.

### 5. View Database
A **full-featured database browser** with:

**Four tabbed views:**
- Managers Tab — table with Name, ID, Phone, Email, Department, Shift, Experience
- Employees Tab — table with Name, ID, Phone, Email, Role, Department, Shift
- Rooms Tab — table with Room Number, Availability, Status, Price, Bed Type
- Drivers Tab — table with Name, ID, Phone, License, Vehicle Type, Vehicle Number

**Live Search:** A search bar filters all visible records in real time across any visible column.

**Edit Dialog:** Clicking the Edit button on any row opens a `Dialog` modal with pre-filled form fields. Changes are saved via a `PUT` API call.

**Delete:** A Delete button on each row removes the record via a `DELETE` API call with instant UI refresh.

---

## 🛎️ Receptionist Panel — Features

### 1. Add New Customer (Check-In)
A comprehensive check-in form with:
- Document Type (Passport / Driving License / Aadhaar / Voter ID)
- Full Name, Date of Birth, Gender, Country
- Phone Number, Email Address
- Room Allocation (dropdown showing **only Available rooms**)
- Security Deposit amount
- Check-in time is **auto-set** to the current date/time on form load

**Smart room management:** When a customer is added, the allocated room's `availability` is automatically updated from `"Available"` to `"Occupied"` in the database.

**Auto-generates** Customer ID: `CUS0001`, `CUS0002`, etc.

### 2. List All Customers
A table view of all registered customers showing:
- Customer ID, Name, Document Type, Gender, Country
- Allocated Room, Check-in Time, Checkout Time
- Phone, Email, Deposit

### 3. List All Rooms
Displays all rooms with their current state:
- Room Number, Availability, Status, Bed Type, Price

### 4. List All Employees
Displays all staff members with full details.

### 5. See Manager Info
Displays the registered manager(s) and their contact/shift information for quick reference.

### 6. Update Customer Checkout
Receptionist enters a Customer ID to look up a guest, then confirms checkout. This:
- Records the checkout timestamp on the customer record
- Automatically flips the room's `availability` back to `"Available"`

### 7. Update Customer Room Status (Room Transfer)
Transfers a customer from their current room to a new one:
- Looks up customer by ID
- Receptionist selects a new available room
- Old room → set to `"Available"`
- New room → set to `"Occupied"`
- Customer record updated with new room number

### 8. Update Room Status
Manually override a room's availability status — useful for marking rooms as "Under Maintenance" or "Clean/Dirty" after housekeeping.

### 9. Allocate Pickup
Assigns a hotel driver to pick up a customer:
- Receptionist selects a customer and an available driver
- Creates the pickup assignment record

---

## 🧩 Component Breakdown

### `App.tsx` — Root Router
Manages the top-level page state with `useState<"home" | "login" | "admin" | "receptionist">`. Passes `onLogin`, `onLogout`, and `onNavigate` callbacks down to child components. Also renders the `<Toaster />` globally for toast notifications.

### `HomePage.tsx` — Landing Page
- Full-screen hero section with Unsplash hotel background image
- Dual gradient overlay (`from-black via-black/80`) for cinematic effect
- Animated hero text using `motion/react` with `initial/animate` transitions
- Features grid showcasing: Secure Access, Staff Management, Real-time Data, Smart Analytics, Fast Operations, Scalable System

### `LoginPage.tsx` — Authentication
- Dark card with blur orb backgrounds
- Icon-prefixed input fields (User icon, Lock icon)
- Error state with animated alert
- Demo credentials panel at the bottom

### `AdminDashboard.tsx` + `ReceptionistDashboard.tsx` — Navigation Hubs
Both follow identical architecture:
- A `menuItems` array defines each module (id, label, icon, color)
- `renderView()` switch statement maps `currentView` to the correct sub-component
- Default view renders the card grid; each card sets `currentView` on click
- Sub-components receive `onBack` callback to return to the hub

### `ViewDatabase.tsx` — Database Browser
Most complex component in the project:
- Fetches all 4 entity types in parallel with `Promise.all`
- Local state for `searchQuery`, `editDialog`, and `editFormData`
- Dynamic tab rendering with `Tabs` component
- Search filters applied with `.filter()` on all string fields
- Edit dialog with dynamic form fields per entity type
- Full CRUD: Create (from other components), Read, Update (inline edit), Delete

### `AddCustomer.tsx` — Check-In Form
- Fetches available rooms on mount, filters by `availability === "Available"`
- Auto-sets check-in time using `toLocaleString('en-GB', ...)`
- On submit: creates customer record AND updates room availability atomically via the API

### `ImageWithFallback.tsx`
A wrapper around `<img>` that catches `onError` events and renders a fallback placeholder — ensures UI never breaks from broken image URLs.

---

## 🌐 API Endpoints

All endpoints are prefixed with `/make-server-9913111a/` and hosted at:
`https://sabaaxxuuzghtfzdbwmo.supabase.co/functions/v1/`

### Health & Status
| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Server health check |
| GET | `/db-status` | Database connectivity check |

### Managers
| Method | Endpoint | Description |
|---|---|---|
| GET | `/managers` | List all managers |
| POST | `/managers` | Create a manager |
| PUT | `/managers/:id` | Update a manager |
| DELETE | `/managers/:id` | Delete a manager |

### Employees
| Method | Endpoint | Description |
|---|---|---|
| GET | `/employees` | List all employees |
| POST | `/employees` | Create an employee |
| PUT | `/employees/:id` | Update an employee |
| DELETE | `/employees/:id` | Delete an employee |

### Rooms
| Method | Endpoint | Description |
|---|---|---|
| GET | `/rooms` | List all rooms |
| POST | `/rooms` | Create a room |
| PUT | `/rooms/:id` | Update a room |
| DELETE | `/rooms/:id` | Delete a room |

### Drivers
| Method | Endpoint | Description |
|---|---|---|
| GET | `/drivers` | List all drivers |
| POST | `/drivers` | Create a driver |
| PUT | `/drivers/:id` | Update a driver |
| DELETE | `/drivers/:id` | Delete a driver |

### Customers
| Method | Endpoint | Description |
|---|---|---|
| GET | `/customers` | List all customers |
| GET | `/customers/:id` | Get customer by customer_id |
| POST | `/customers` | Create a customer (also marks room Occupied) |
| PUT | `/customers/:id` | Update customer (checkout or room transfer) |
| DELETE | `/customers/:id` | Delete customer (also marks room Available) |

---

## 📊 Data Models

### Manager
```typescript
{
  id: string;           // UUID (internal)
  manager_id: string;   // "MGR0001"
  name: string;
  phone: string;
  email: string;
  department: string;
  shift: "Morning" | "Evening" | "Night";
  experience: string;   // years
}
```

### Employee
```typescript
{
  id: string;
  employee_id: string;  // "EMP0001"
  name: string;
  phone: string;
  email: string;
  role: string;
  department: string;
  shift: string;
  date_of_joining: string;
}
```

### Room
```typescript
{
  id: string;
  room_number: string;
  availability: "Available" | "Occupied" | "Under Maintenance";
  status: "Clean" | "Dirty" | "Inspected";
  price: string;        // per night, digits only
  bed_type: "Single" | "Double" | "Queen" | "King" | "Twin";
}
```

### Driver
```typescript
{
  id: string;
  driver_id: string;    // "DRV0001"
  name: string;
  phone: string;
  license_number: string;
  vehicle_type: string;
  vehicle_number: string;
  availability: string;
}
```

### Customer
```typescript
{
  id: string;
  customer_id: string;  // "CUS0001"
  document_type: "Passport" | "Driving License" | "Aadhaar" | "Voter ID";
  name: string;
  birth_date: string;
  gender: string;
  country: string;
  phone: string;
  email: string;
  allocated_room: string;   // room_number reference
  deposit: string;
  checkin_time: string;     // formatted datetime string
  checkout_time: string | null;
}
```

---

## ✨ Animations & UX

### Motion (Framer Motion) Usage

**Button/Card Hover & Tap:**
```tsx
<motion.div whileHover={{ scale: 1.05, y: -8 }} whileTap={{ scale: 0.98 }}>
```

**Page Entrance Animation (Hero):**
```tsx
<motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.8 }}>
```

**CTA Button Pulse:**
```tsx
<motion.div whileHover={{ scale: 1.02 }} whileTap={{ scale: 0.98 }}>
```

### Toast Notifications (Sonner)
Every API operation provides instant user feedback:
- `toast.success("Manager added successfully!")` — green toast
- `toast.error("Please fill all fields")` — red toast
- `toast.error("Failed to fetch data")` — network error feedback

### Transition Effects
- All hover color changes use Tailwind's `transition-colors` class
- Card backgrounds transition between `#2F2F2F` → `#3F3F3F` on hover
- Glow overlays fade in with `transition-opacity`
- Buttons scale smoothly with Motion's spring physics

---

## 🚀 How to Run Locally

### Prerequisites
- Node.js >= 18
- npm >= 9

### Installation

```bash
# 1. Clone or extract the project
cd hotel_project

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

The app will be available at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

Output will be in the `dist/` folder, ready to deploy to any static hosting (Vercel, Netlify, GitHub Pages, etc.).

### Demo Credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Receptionist | `receptionist` | `receptionist123` |

### Backend
The backend (Supabase Edge Function) is already deployed and live. The `projectId` and `publicAnonKey` in `src/utils/supabase/info.tsx` point to the live Supabase project. No backend setup is required to run the frontend.

---

## 📝 Notes & Known Limitations

- **Authentication is frontend-only** — credentials are hardcoded. No session persistence across page refreshes.
- **No multi-user concurrency handling** — last-write-wins on concurrent edits.
- **IDs are sequential counters** — if records are deleted, the next ID may not be perfectly sequential.
- **No image uploads** — room/staff photos are not supported.
- **Single hotel instance** — the system is designed for one hotel property.

---

*Built for Taj Groups Hotel Management — Powered by React, Supabase, Hono & Tailwind CSS*
