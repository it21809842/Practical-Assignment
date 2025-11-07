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

### Step 6: Test the Application

1. **Sign Up:**
   - Click "Don't have an account? Sign up"
   - Enter an email and password (minimum 6 characters)
   - Check your email for confirmation (Supabase sends a confirmation email)
   - Click the confirmation link

2. **Sign In:**
   - After confirming your email, sign in with your credentials
   - You'll be redirected to the `/tasks` page

3. **Manage Tasks:**
   - Add tasks using the form
   - Mark tasks as completed by clicking the checkbox
   - Delete tasks using the Delete button
   - Sign out when done

## 🚢 Deployment to Vercel

### Option 1: Deploy via Vercel Dashboard

1. **Push your code to GitHub:**
   \`\`\`bash
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin <your-github-repo-url>
   git push -u origin main
   \`\`\`

2. **Deploy on Vercel:**
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "Add New Project"
   - Import your GitHub repository
   - Configure the project:
     - Framework Preset: Next.js
     - Root Directory: `./`
   - Add environment variables:
     - `NEXT_PUBLIC_SUPABASE_URL`
     - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - Click "Deploy"

3. **Wait for deployment:**
   - Vercel will build and deploy your app
   - You'll get a production URL (e.g., `https://your-app.vercel.app`)

### Option 2: Deploy via Vercel CLI

1. **Install Vercel CLI:**
   \`\`\`bash
   npm install -g vercel
   \`\`\`

2. **Deploy:**
   \`\`\`bash
   vercel
   \`\`\`

3. **Follow the prompts:**
   - Link to existing project or create new
   - Add environment variables when prompted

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

## 🐛 Troubleshooting

### Issue: "Cannot connect to Supabase"
- Check that your `.env.local` file has the correct credentials
- Verify that the Supabase project is active
- Restart the development server

### Issue: "Email confirmation required"
- Check your email inbox (and spam folder)
- Click the confirmation link sent by Supabase
- For development, you can disable email confirmation in Supabase settings

### Issue: "Tasks not showing up"
- Ensure you're signed in
- Check browser console for errors
- Verify that RLS policies are set up correctly in Supabase

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Supabase Documentation](https://supabase.com/docs)
- [React Hook Form Documentation](https://react-hook-form.com/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Development Notes

### Approach
1. Started with Next.js 15 App Router for modern React patterns
2. Integrated Supabase for authentication and database (BaaS approach)
3. Implemented Row Level Security for data isolation
4. Used React Hook Form for performant form handling
5. Applied Tailwind CSS for rapid, responsive UI development
6. Followed Next.js best practices (Server Components where possible, Client Components for interactivity)

### Considerations
- **Security First**: Implemented RLS policies to ensure users can only access their own data
- **Type Safety**: Used TypeScript throughout for better developer experience
- **Performance**: Leveraged Next.js 15 features and React Hook Form for optimal performance
- **User Experience**: Added loading states, error handling, and responsive design
- **Scalability**: Used Supabase's scalable infrastructure and Next.js's optimizations

---

**Built with ❤️ using Next.js and Supabase**
