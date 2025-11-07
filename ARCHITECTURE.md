# Project Architecture

## System Overview

\`\`\`
┌─────────────────────────────────────────────────────────────┐
│                         USER                                │
│                    (Web Browser)                            │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ HTTPS
                         │
┌────────────────────────▼────────────────────────────────────┐
│                     VERCEL CDN                              │
│              (Deployment Platform)                          │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  NEXT.JS APP                                │
│                 (App Router)                                │
│                                                             │
│  ┌─────────────────────────────────────────────────┐       │
│  │  Pages                                          │       │
│  │  • /login (Auth)                                │       │
│  │  • /tasks (Task Management)                     │       │
│  └─────────────────────────────────────────────────┘       │
│                                                             │
│  ┌─────────────────────────────────────────────────┐       │
│  │  Middleware                                     │       │
│  │  • Route Protection                             │       │
│  │  • Auth Check                                   │       │
│  └─────────────────────────────────────────────────┘       │
│                                                             │
│  ┌─────────────────────────────────────────────────┐       │
│  │  Supabase Client                                │       │
│  │  • Browser Client                               │       │
│  │  • Server Client                                │       │
│  └─────────────────────────────────────────────────┘       │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ API Calls
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  SUPABASE                                   │
│             (Backend as a Service)                          │
│                                                             │
│  ┌─────────────────────────────────────────────────┐       │
│  │  Authentication                                 │       │
│  │  • Email/Password Auth                          │       │
│  │  • Session Management                           │       │
│  │  • Email Confirmation                           │       │
│  └─────────────────────────────────────────────────┘       │
│                                                             │
│  ┌─────────────────────────────────────────────────┐       │
│  │  PostgreSQL Database                            │       │
│  │  • tasks table                                  │       │
│  │  • Row Level Security                           │       │
│  │  • Indexes                                      │       │
│  └─────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
\`\`\`

## Data Flow

### Sign Up Flow
\`\`\`
User enters email/password
        │
        ▼
Next.js /login page
        │
        ▼
React Hook Form validation
        │
        ▼
Supabase Auth API
        │
        ▼
Email confirmation sent
        │
        ▼
User clicks link
        │
        ▼
Account confirmed
        │
        ▼
User can sign in
\`\`\`

### Sign In Flow
\`\`\`
User enters credentials
        │
        ▼
Next.js /login page
        │
        ▼
Supabase Auth API
        │
        ▼
Session created
        │
        ▼
Cookie set
        │
        ▼
Redirect to /tasks
\`\`\`

### Create Task Flow
\`\`\`
User enters task title
        │
        ▼
React Hook Form
        │
        ▼
Form validation
        │
        ▼
Submit handler
        │
        ▼
Supabase client
        │
        ▼
INSERT into tasks table
        │
        ▼
RLS policy check (user_id matches)
        │
        ▼
Task saved
        │
        ▼
Fetch updated task list
        │
        ▼
UI updates
\`\`\`

### Load Tasks Flow
\`\`\`
User navigates to /tasks
        │
        ▼
Middleware checks auth
        │
        ▼
Component loads
        │
        ▼
useEffect runs
        │
        ▼
Supabase query
        │
        ▼
SELECT * FROM tasks
        │
        ▼
RLS policy applies (WHERE user_id = auth.uid())
        │
        ▼
Only user's tasks returned
        │
        ▼
State updated
        │
        ▼
UI renders tasks
\`\`\`

## File Structure Explained

\`\`\`
TaskAssignment/
│
├── app/                          # Next.js App Router
│   ├── layout.tsx               # Root layout (wraps all pages)
│   ├── page.tsx                 # Home page (redirects to /login)
│   ├── globals.css              # Global styles (Tailwind)
│   │
│   ├── login/                   # Login route
│   │   └── page.tsx            # Login/Signup page (Client Component)
│   │
│   └── tasks/                   # Tasks route (protected)
│       └── page.tsx            # Tasks management page (Client Component)
│
├── lib/                         # Utility libraries
│   ├── supabase/
│   │   ├── client.ts           # Browser Supabase client
│   │   └── server.ts           # Server Supabase client
│   └── types/
│       └── database.types.ts   # TypeScript database types
│
├── supabase/                    # Supabase configuration
│   └── migrations/
│       ├── 001_create_tasks_table.sql  # Database schema
│       └── 002_seed_data.sql           # Optional seed data
│
├── middleware.ts                # Route protection middleware
│
├── Configuration Files
├── package.json                 # Dependencies
├── tsconfig.json               # TypeScript config
├── tailwind.config.ts          # Tailwind config
├── postcss.config.mjs          # PostCSS config
├── next.config.js              # Next.js config
├── .env.local.example          # Environment variables template
├── .env.local                  # Your actual env vars (not committed)
└── .gitignore                  # Files to not commit

├── Documentation
├── README.md                   # Main documentation
├── START_HERE.md              # Quick start guide
├── SETUP_GUIDE.md             # Detailed setup
├── DEPLOYMENT.md              # Deployment instructions
├── CHECKLIST.md               # Progress checklist
├── TROUBLESHOOTING.md         # Common issues
└── ARCHITECTURE.md            # This file
\`\`\`

## Component Architecture

### /login Page (Client Component)
\`\`\`typescript
LoginPage
├── State Management
│   ├── email (useState)
│   ├── password (useState)
│   ├── loading (useState)
│   ├── error (useState)
│   └── isSignUp (useState)
│
├── Functions
│   ├── handleAuth() - Sign up or sign in
│   └── Toggle between sign up/in
│
└── UI
    ├── Form (email + password inputs)
    ├── Submit button
    ├── Error/success messages
    └── Toggle link
\`\`\`

### /tasks Page (Client Component)
\`\`\`typescript
TasksPage
├── State Management
│   ├── tasks (useState<Task[]>)
│   ├── loading (useState)
│   └── userEmail (useState)
│
├── React Hook Form
│   ├── register (form field registration)
│   ├── handleSubmit (form submission)
│   └── validation rules
│
├── Functions
│   ├── checkUser() - Verify authentication
│   ├── fetchTasks() - Load tasks from DB
│   ├── onSubmit() - Create new task
│   ├── deleteTask() - Delete a task
│   ├── toggleComplete() - Update task status
│   └── handleSignOut() - Sign out user
│
└── UI
    ├── Header (title + sign out)
    ├── Add Task Form
    └── Task List
        └── Task Item (checkbox + title + delete)
\`\`\`

## Database Schema

### tasks Table
\`\`\`sql
CREATE TABLE tasks (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  title       TEXT NOT NULL,
  completed   BOOLEAN DEFAULT FALSE,
  created_at  TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
\`\`\`

### Relationships
\`\`\`
auth.users (Supabase managed)
    │
    │ 1:N relationship
    │
    ▼
tasks (user_id foreign key)
\`\`\`

### Row Level Security Policies

\`\`\`sql
-- SELECT: Users can only view their own tasks
CREATE POLICY "Users can view own tasks"
  ON tasks FOR SELECT
  USING (auth.uid() = user_id);

-- INSERT: Users can only create tasks for themselves
CREATE POLICY "Users can insert own tasks"
  ON tasks FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- UPDATE: Users can only update their own tasks
CREATE POLICY "Users can update own tasks"
  ON tasks FOR UPDATE
  USING (auth.uid() = user_id);

-- DELETE: Users can only delete their own tasks
CREATE POLICY "Users can delete own tasks"
  ON tasks FOR DELETE
  USING (auth.uid() = user_id);
\`\`\`

## Authentication Flow Detail

\`\`\`
┌──────────────────────────────────────────────────────┐
│ User not authenticated                               │
│                                                      │
│ Tries to access /tasks                              │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│ Middleware (middleware.ts)                           │
│                                                      │
│ - Checks for auth session                           │
│ - No session found                                   │
│ - Redirects to /login                               │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│ /login page                                          │
│                                                      │
│ User signs in                                        │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│ Supabase Auth                                        │
│                                                      │
│ - Validates credentials                             │
│ - Creates session                                   │
│ - Sets cookie                                       │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│ Redirect to /tasks                                   │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│ Middleware                                           │
│                                                      │
│ - Checks session                                     │
│ - Session valid                                      │
│ - Allows access                                      │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│ /tasks page loads                                    │
│                                                      │
│ User can manage tasks                                │
└──────────────────────────────────────────────────────┘
\`\`\`

## Technology Stack

### Frontend
- **Next.js 15**: React framework with App Router
- **React 18**: UI library
- **TypeScript**: Type safety
- **Tailwind CSS**: Styling
- **React Hook Form**: Form management

### Backend
- **Supabase Auth**: User authentication
- **Supabase Database**: PostgreSQL database
- **Supabase RLS**: Row Level Security

### Deployment
- **Vercel**: Hosting platform
- **Git/GitHub**: Version control

## Security Layers

\`\`\`
┌─────────────────────────────────────────────────┐
│ Layer 1: Middleware                             │
│ - Redirects unauthenticated users              │
│ - Checks session validity                      │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│ Layer 2: Supabase Client                        │
│ - Requires valid session                       │
│ - Sends auth token with requests               │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│ Layer 3: Row Level Security                     │
│ - Database-level security                      │
│ - Users can only access own data              │
│ - Cannot be bypassed                           │
└─────────────────────────────────────────────────┘
\`\`\`

## Performance Optimizations

1. **Server Components**: Default in App Router (faster initial load)
2. **Client Components**: Only where needed (interactivity)
3. **Database Indexes**: On user_id for faster queries
4. **React Hook Form**: Optimized re-renders
5. **Tailwind CSS**: Purged unused styles in production
6. **Vercel Edge Network**: Global CDN for fast delivery

## Environment Variables

\`\`\`
Development (.env.local)
    ├── NEXT_PUBLIC_SUPABASE_URL
    └── NEXT_PUBLIC_SUPABASE_ANON_KEY

Production (Vercel)
    ├── NEXT_PUBLIC_SUPABASE_URL
    └── NEXT_PUBLIC_SUPABASE_ANON_KEY
\`\`\`

Note: `NEXT_PUBLIC_` prefix makes vars available in browser

## Build Process

\`\`\`
npm run build
    │
    ├── TypeScript compilation
    │
    ├── Next.js build
    │   ├── Page optimization
    │   ├── Code splitting
    │   └── Static generation
    │
    ├── Tailwind CSS processing
    │   ├── Parse classes
    │   ├── Generate CSS
    │   └── Purge unused styles
    │
    └── Output to .next/
\`\`\`

## Request Flow Example

### Creating a Task

\`\`\`
1. User types "Buy groceries" and clicks Add Task
   ↓
2. React Hook Form validates input (min 3 chars)
   ↓
3. onSubmit handler called
   ↓
4. Get current user from Supabase
   ↓
5. Call supabase.from('tasks').insert({
      title: "Buy groceries",
      user_id: "abc-123",
      completed: false
   })
   ↓
6. Request sent to Supabase with auth token
   ↓
7. Supabase checks RLS policy:
   - Is user authenticated? ✓
   - Does user_id match auth.uid()? ✓
   - INSERT allowed? ✓
   ↓
8. Row inserted into database
   ↓
9. Success response returned
   ↓
10. fetchTasks() called to refresh list
   ↓
11. New task appears in UI
\`\`\`

---

This architecture provides:
- ✅ Security (multi-layer protection)
- ✅ Scalability (Supabase + Vercel handle traffic)
- ✅ Performance (optimized builds, CDN)
- ✅ Developer Experience (TypeScript, modern tools)
- ✅ User Experience (fast, responsive, reliable)
