# CampusConnect – Smart Teacher Availability System

## Live Demo (Frontend)
Open `CampusConnect.html` in any modern browser — fully functional with in-browser state.

---

## Demo Accounts

### 🎓 Students
| Name | Email | Password |
|------|-------|----------|
| Aditya Kapoor | aditya@student.cc.edu | password123 |
| Sneha Reddy | sneha@student.cc.edu | password123 |
| Rohit Verma | rohit@student.cc.edu | password123 |

### 👨‍🏫 Teachers
| Name | Email | Password |
|------|-------|----------|
| Dr. Priya Sharma | priya@cc.edu | password123 |
| Prof. Rahul Mehta | rahul@cc.edu | password123 |
| Dr. Anita Joshi | anita@cc.edu | password123 |
| Prof. Sanjay Kumar | sanjay@cc.edu | password123 |
| Dr. Meera Patel | meera@cc.edu | password123 |
| Prof. Vikram Singh | vikram@cc.edu | password123 |

---

## Features Implemented

### ✅ Authentication System
- Separate login/signup for Students and Teachers
- Role-based dashboards (Teacher / Student)
- JWT-style session with localStorage persistence
- Demo accounts with one-click login

### ✅ Teacher Dashboard
- Live clock and greeting
- Stats: Total Slots / Available / In Lecture / Busy
- Current + Next slot preview
- Quick profile with subjects, cabin, phone

### ✅ Teacher Timetable
- All 7 predefined time slots (9:00–17:30)
- Inline edit: subject, status per slot
- Real-time current slot highlighting with teal indicator
- Status dropdown: Available / In Lecture / Busy
- Changes reflect immediately via Context state

### ✅ Student Dashboard
- Live stats: Total Teachers / Available Now / In Lecture
- Teacher cards grid with current slot info
- Representative role status display

### ✅ Find Teachers (Student)
- Smart search bar with 300ms debounce + dropdown suggestions
- Search by: name, department, designation
- Filter by: Department, Status
- Color-coded teacher cards with live status dots
- Click → Full Teacher Profile view

### ✅ Teacher Profile View
- Full today's timetable with current slot highlighted
- Live availability status badge
- Cabin location info
- Interactive Campus Map with pin markers + hover tooltips
- Request CR/GR/BR role directly from profile

### ✅ Campus Map
- Interactive SVG map with building blocks (A–E)
- Color-coded pins per teacher status
- Hover tooltip showing name, cabin, status
- Visual road/pathway layout

### ✅ Department + Division Filtering
- Filter teachers by department in Find Teachers
- Representatives page filters by dept + division

### ✅ Representative System (CR / GR / BR)
- Students request roles from any teacher
- Teachers approve/reject from Representatives page
- Approved students get visible badges on their profile
- Pending count shown as notification dot in sidebar

### ✅ Teacher View for Representatives
- Dedicated section showing all approved CR/GR/BR
- Filter by department and division
- Shows student avatar, name, department, division badge

### ✅ Chat + Announcement System
- Only approved CR/GR/BR students can chat with teachers
- Locked page for unauthorized students
- Modern chat UI with timestamps
- Teachers can send: regular messages, 📢 Announcements, 📋 Assignments
- Message type badges (color-coded)
- Real-time scroll to latest message

### ✅ Announcements Page
- Teachers post announcements/assignments
- All users can view broadcast announcements
- Color-coded by type (amber = announcement, purple = assignment)

---

## Architecture

### Frontend (Standalone React)
```
campusconnect.html          — Complete single-file React app
├── AppContext               — Global state management
├── AppProvider             — Auth, teachers, slots, reps, messages
├── AuthPage                — Login/Signup with demo accounts
├── Sidebar                 — Role-aware navigation
├── TeacherDashboard        — Stats, current slot, profile summary
├── TeacherTimetable        — Edit slots inline
├── StudentDashboard        — Stats, mini cards, rep status
├── FindTeachers            — Search + filter + teacher cards
├── TeacherProfile          — Full profile + timetable + map
├── CampusMap               — SVG interactive campus map
├── RepresentativesPage     — Approve/reject requests (teacher)
├── MyRolePage              — Request CR/GR/BR (student)
├── ChatPage                — Full messaging UI
└── AnnouncementsPage       — Post/view announcements
```

### Backend (Node.js + Express + SQLite)
```
backend/
├── server.js               — Express + Socket.io server
├── seed.js                 — DB seed with sample data
├── models/
│   └── index.js            — Sequelize models (User, TeacherProfile, TimeSlot, etc.)
├── middleware/
│   └── auth.js             — JWT middleware
└── routes/
    ├── auth.js             — POST /signup, POST /login
    ├── teachers.js         — CRUD teachers, slots
    └── misc.js             — Representatives, messages
```

---

## Database Schema

### Users
```sql
id, name, email, password (bcrypt), role (student|teacher),
department, division, avatar, createdAt, updatedAt
```

### TeacherProfiles
```sql
id, userId (FK), designation, cabin, cabinLat, cabinLng,
currentStatus (available|busy|in_lecture), phone, subjects (JSON)
```

### TimeSlots
```sql
id, teacherId (FK), slotIndex (0-6), startTime, endTime,
subject, status (available|busy|in_lecture), date (DATEONLY)
```

### RepresentativeRequests
```sql
id, studentId (FK), teacherId (FK), roleType (CR|GR|BR),
status (pending|approved|rejected), department, division
```

### Messages
```sql
id, senderId (FK), receiverId (FK), content,
type (message|announcement|assignment), isRead, createdAt
```

---

## REST API Endpoints

### Auth
```
POST /api/auth/signup         — Register user
POST /api/auth/login          — Login
```

### Teachers
```
GET  /api/teachers            — List all teachers (search, department filters)
GET  /api/teachers/:id        — Teacher profile + today's slots
PUT  /api/teachers/profile/me — Update own profile (teacher only)
GET  /api/teachers/slots/today — Get my timetable (teacher only)
PUT  /api/teachers/slots/:id  — Update a slot (teacher only)
GET  /api/teachers/representatives/list — Get approved reps (teacher only)
```

### Representatives
```
POST /api/representatives/request — Request a role (student)
GET  /api/representatives/my-status — My role requests (student)
PUT  /api/representatives/:id — Approve/reject request (teacher)
GET  /api/representatives/pending — Pending requests (teacher)
```

### Messages
```
POST /api/messages/send          — Send message/announcement
GET  /api/messages/conversation/:userId — Get conversation
GET  /api/messages/announcements — Get all announcements
```

---

## Running the Backend

```bash
cd backend
npm install
node server.js
# → http://localhost:5000
```

### Environment Variables (.env)
```
PORT=5000
JWT_SECRET=campusconnect_secret_2024
```

---

## Socket.io Events

| Event | Direction | Description |
|-------|-----------|-------------|
| `join` | Client→Server | Register user connection |
| `slot_update` | Client→Server | Broadcast slot change |
| `slot_updated` | Server→All | Receive slot change |
| `status_update` | Client→Server | Teacher status change |
| `teacher_status_updated` | Server→All | Receive status change |
| `send_message` | Client→Server | Send chat message |
| `new_message` | Server→Client | Receive chat message |

---

## Design System

- **Theme**: Dark glassmorphism with teal/purple accents
- **Font**: Outfit (headings, logo) + DM Sans (body)
- **Status Colors**: 🟢 Green = Available · 🟡 Yellow = In Lecture · 🔴 Red = Busy
- **Glass Cards**: `rgba(255,255,255,0.04)` + `backdrop-filter: blur(20px)`
- **Glow effects**: Status-colored box shadows on active elements
- **Animations**: fadeIn, slideIn, shimmer skeleton, spin loader

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 (CDN), vanilla CSS |
| Backend | Node.js + Express 4 |
| Database | SQLite (via Sequelize ORM) |
| Auth | JWT (jsonwebtoken + bcryptjs) |
| Realtime | Socket.io 4 |
| Map | Custom SVG campus map |
