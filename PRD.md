# Todo App - Product Requirements Document (PRD)

## 1. Product Overview

**Product Name:** DailyTask

**Vision:** A minimalistic daily task manager that bridges the simplicity of pen-and-paper todo lists with the power of digital history tracking.

**Target Users:** Individuals who prefer daily task management wanting to maintain the simplicity of daily planning while accessing historical records.

---

## 2. Core Philosophy

- **Daily Focus:** Each day is a fresh slate - tasks are bound to specific dates
- **No Task Rollover:** Incomplete tasks stay with their date (mimicking paper journals)
- **Minimalism First:** Clean, distraction-free interface
- **History as Archive:** Past days are read-only records, not active workspaces

---

## 3. Technical Stack

- **Frontend:** React + TailwindCSS
- **Backend:** Express.js
- **Database:** Prisma ORM
- **Authentication:** Username/Password (JWT-based)

---

## 4. Feature Requirements

### 4.1 Public Pages

#### Landing Page (Homepage)

- **Purpose:** Introduce the app and convert visitors to users
- **Content:**
  - Hero section with tagline (e.g., "Your Daily Tasks, Preserved Forever")
  - Key features showcase (3-4 highlights)
  - Call-to-action buttons (Login/Register)
- **Design:** Modern, Clean, Minimalistic, with smooth animations

---

### 4.2 Authentication

#### Registration Page

- **Fields:**
  - Username (unique, 3-20 characters)
  - Password (min 8 characters)
  - Confirm Password
- **Validation:**
  - Client-side and server-side validation
  - Check username availability
  - Password strength indicator

#### Login Page

- **Fields:**
  - Username
  - Password
- **Features:**
  - "Remember me" option
  - Error handling for invalid credentials
  - Link to registration page

---

### 4.3 Daily Task View (Primary Interface)

#### Layout

- **Header:**

  - Current date prominently displayed (e.g., "Friday, October 24, 2025")
  - Date picker to navigate to different days
  - User menu (logout, view history)

- **Task Input:**

  - Text input field for new tasks
  - Expandable textarea for description (optional)
  - Priority selector (High, Medium, Low)
  - "Add Task" button
  - Quick add on Enter key

- **Task List:**
  - Display all tasks for selected date
  - Each task shows:
    - Checkbox (mark as complete)
    - Task title (strikethrough when completed)
    - Task description (if present, shown below title in muted/smaller text)
    - Priority indicator (colored badge/dot)
    - Edit button
    - Delete button
  - Sort by: Priority (High → Low), then updatedAt time

#### Task States

- **Active:** Normal display
- **Completed:** Strikethrough text, checkbox checked, remains visible
- **No Deletion of State:** Completed tasks stay completed in history

---

### 4.4 Task Management

#### Create Task

- Task Title (required, 1-200 characters)
- Task Description (optional, max 1000 characters)
- Priority level (required: High/Medium/Low)
- Automatically assigned to currently viewed date

#### Update Task

- Edit task title
- Edit task description
- Change priority
- Cannot change date (tasks are date-bound)
- Modal or inline editing

#### Delete Task

- Permanent deletion from database

#### Mark Complete/Incomplete

- Toggle checkbox
- Visual feedback (strikethrough)
- Persists in history with completion state

---

### 4.5 History View

#### All Tasks View

- **Display:**
  - Grouped by date
  - Each date section shows:
    - Date header
    - All tasks from that day (completed shown with strikethrough)
    - Task count (e.g., "5 tasks, 3 completed")
- **Filters:**

  - Priority filter (All/High/Medium/Low)
  - Date range filter (optional enhancement)
  - Completion status (All/Completed/Incomplete)

- **Interaction:**
  - Click on a date to view in Daily Task View
  - Read-only display (no editing from history view)
  - Pagination or infinite scroll for performance

---

## 5. Data Model (Prisma Schema)

```prisma
model User {
  id        String   @id @default(cuid())
  username  String   @unique
  password  String   // hashed
  createdAt DateTime @default(now())
  tasks     Task[]
}

model Task {
  id          String   @id @default(cuid())
  title       String
  description String?  // optional
  priority    Priority
  isCompleted Boolean  @default(false)
  date        DateTime // Date this task belongs to (date only, no time)
  updatedAt   DateTime @updatedAt
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId, date])
}

enum Priority {
  HIGH
  MEDIUM
  LOW
}
```

---

## 6. API Endpoints

### Authentication

- `POST /api/auth/register` - Create new user
- `POST /api/auth/login` - Login user (returns JWT)
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user info

### Tasks

- `GET /api/tasks?date=YYYY-MM-DD` - Get tasks for specific date
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task
- `PATCH /api/tasks/:id/toggle` - Toggle completion status
- `GET /api/tasks/history?priority=HIGH&limit=50&offset=0` - Get task history with filters

---

## 7. UI/UX Guidelines

### Design Principles

- **Inspiration:** Notion app design
- **Minimalism:** Remove all unnecessary elements
- **Focus:** Daily view is the primary interface
- **Speed:** Fast task entry, minimal clicks
- **Clarity:** Clear visual hierarchy

### Color Scheme

- **Priority Colors:**
  - High: Red/Orange (#ef4444)
  - Medium: Yellow/Amber (#f59e0b)
  - Low: Blue/Gray (#6b7280)

### Typography

- Clean, readable fonts (e.g., Inter, Poppins)
- Clear hierarchy with font sizes

### Responsive Design

- Mobile-first approach
- Works on desktop, tablet, and mobile

---

## 8. Future Enhancements (Out of Scope for V1)

- Tags/categories for tasks
- Dark mode
- OAuth login (Google, GitHub)
- Export tasks (CSV, PDF)
- Task statistics/analytics
- Recurring tasks
- Time tracking
- Collaboration features
- Mobile app

---

## 9. Success Metrics

- User registration and retention
- Daily active users
- Average tasks created per user per day
- Task completion rate
- Page load performance (<2s)

---

## 10. Development Phases

### Phase 1: Foundation

- Setup project structure
- Database schema with Prisma
- Authentication system
- Basic CRUD API

### Phase 2: Core Features

- Daily Task View UI
- Task management (add, edit, delete, toggle)
- Priority system

### Phase 3: History & Polish

- History view with filters
- Landing page
- UI polish and responsive design
- Testing and bug fixes

### Phase 4: Deployment

- Environment setup
- Deploy backend and frontend
- Documentation for resume

---

## 11. Technical Considerations

- **Security:**

  - Password hashing (bcrypt)
  - JWT token expiration
  - Input sanitization
  - CORS configuration

- **Performance:**

  - Database indexing on userId + date
  - Pagination for history
  - Debouncing on search/filters

- **Error Handling:**
  - User-friendly error messages
  - Logging for debugging
