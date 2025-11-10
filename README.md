# Task Management App

A simple and elegant task management application built with Next.js 15, Supabase, and TypeScript. Users can sign up, sign in, and manage their personal tasks with full CRUD operations.

## 🚀 Features

- **Authentication**: Email/password authentication using Supabase Auth
- **Task Management**: Create, read, update, and delete tasks
- **Task Status**: Mark tasks as completed with a checkbox
- **User Isolation**: Each user can only view and manage their own tasks (Row Level Security)
- **Form Validation**: React Hook Form for efficient form handling
- **Responsive UI**: Beautiful, mobile-friendly interface with Tailwind CSS
- **Real-time**: Powered by Supabase for instant updates

## 🛠️ Tech Stack

- **Framework**: Next.js 15+ (App Router)
- **Language**: TypeScript
- **Authentication & Database**: Supabase
- **Form Management**: React Hook Form
- **Styling**: Tailwind CSS
- **Deployment**: Vercel

## 📋 Prerequisites

Before you begin, ensure you have:
- Node.js 18+ installed ([Download here](https://nodejs.org/))
- A Supabase account ([Sign up here](https://supabase.com/))
- A Vercel account for deployment ([Sign up here](https://vercel.com/))
- Git installed on your machine

## 🏁 Getting Started

### Step 1: Clone the Repository

\`\`\`bash
git clone <your-repo-url>
cd TaskAssignment
\`\`\`

### Step 2: Install Dependencies

\`\`\`bash
npm install
\`\`\`

### Step 3: Set Up Supabase

1. **Create a new Supabase project:**
   - Go to [Supabase Dashboard](https://app.supabase.com/)
   - Click "New Project"
   - Fill in project details (name, database password, region)
   - Wait for the project to be set up

2. **Get your Supabase credentials:**
   - In your Supabase project dashboard, go to **Settings** → **API**
   - Copy the following:
     - `Project URL` (e.g., https://xxxxx.supabase.co)
     - `anon public` key

3. **Set up the database:**
   - In your Supabase dashboard, go to **SQL Editor**
   - Copy the content from `supabase/migrations/001_create_tasks_table.sql`
   - Paste it into the SQL Editor and click "Run"
   - This will create the `tasks` table with Row Level Security policies

### Step 4: Configure Environment Variables

1. Copy the example environment file:
   \`\`\`bash
   cp .env.local.example .env.local
   \`\`\`

2. Edit `.env.local` and add your Supabase credentials:
   \`\`\`env
   NEXT_PUBLIC_SUPABASE_URL=your-project-url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   \`\`\`

### Step 5: Run the Development Server

\`\`\`bash
npm run dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000) in your browser. You should see the app redirect to the login page.


## 📁 Project Structure

\`\`\`
TaskAssignment/
├── app/
│   ├── login/
│   │   └── page.tsx          # Login/Signup page
│   ├── tasks/
│   │   └── page.tsx          # Tasks management page
│   ├── globals.css           # Global styles
│   ├── layout.tsx            # Root layout
│   └── page.tsx              # Home page (redirects to login)
├── lib/
│   ├── supabase/
│   │   ├── client.ts         # Supabase client (browser)
│   │   └── server.ts         # Supabase client (server)
│   └── types/
│       └── database.types.ts # Database type definitions
├── supabase/
│   └── migrations/
│       ├── 001_create_tasks_table.sql  # Database schema
│       └── 002_seed_data.sql           # Optional seed data
├── .env.local.example        # Environment variables template
├── package.json              # Dependencies
├── tailwind.config.ts        # Tailwind configuration
├── tsconfig.json             # TypeScript configuration
└── README.md                 # This file
\`\`\`

## 🔒 Security Features

- **Row Level Security (RLS)**: Users can only access their own tasks
- **Authentication**: Secure email/password authentication via Supabase
- **Environment Variables**: Sensitive credentials stored in environment variables
- **Server-side Validation**: Supabase policies enforce security on the database level

## 📝 Database Schema

### Tasks Table

| Column      | Type      | Description                    |
|-------------|-----------|--------------------------------|
| id          | UUID      | Primary key (auto-generated)   |
| user_id     | UUID      | Foreign key to auth.users      |
| title       | TEXT      | Task title                     |
| completed   | BOOLEAN   | Task completion status         |
| created_at  | TIMESTAMP | Task creation timestamp        |

## 🎨 UI/UX Features

- Gradient backgrounds for visual appeal
- Card-based layout for better organization
- Hover effects and transitions
- Responsive design (mobile-friendly)
- Loading states for better UX
- Error handling with user-friendly messages
- Form validation with helpful error messages


---

**Built with ❤️ using Next.js and Supabase**
