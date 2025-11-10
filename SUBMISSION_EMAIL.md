# Submission Email Template

**Subject: Practical Assignment Submission - Task Management App**

---

Dear Hiring Team,

Thank you for the opportunity to complete this practical assignment. I have successfully built and deployed the Task Management Application as per the requirements.

## Submission Details

**Live Demo (Vercel):**  
🔗 [YOUR-VERCEL-URL-HERE] *(You'll get this after deploying)*

**GitHub Repository:**  
🔗 https://github.com/it21809842/Practical-Assignment

---

## Project Overview

### Technologies Used
- **Frontend:** Next.js 15.0.3 (App Router) with TypeScript
- **Authentication & Database:** Supabase
- **Form Management:** React Hook Form 7.53.2
- **Styling:** Tailwind CSS 3.4.1
- **Deployment:** Vercel

### Features Implemented
✅ User authentication (sign up/sign in) with Supabase Auth  
✅ Task CRUD operations (Create, Read, Update, Delete)  
✅ Task completion status with checkbox functionality  
✅ User isolation - each user can only view their own tasks  
✅ React Hook Form integration for form validation  
✅ Row Level Security (RLS) policies in Supabase  
✅ Responsive UI with Tailwind CSS  
✅ TypeScript for type safety  

### Pages
- `/` - Redirects to login
- `/login` - Sign in / Sign up page with email authentication
- `/tasks` - Task management dashboard (protected route)

### Database Structure
SQL migration files are included in `/supabase/migrations/`:
- `001_create_tasks_table.sql` - Creates tasks table with RLS policies
- `002_seed_data.sql` - Optional seed data

### Approach & Considerations

**Architecture:**
Built with Next.js 15 App Router using server-client component separation for optimal performance. Implemented separate Supabase clients (browser vs server) for secure authentication with middleware-based session management.

**Key Technical Decisions:**
- **Security-First:** Row Level Security (RLS) policies enforce data isolation at database level—users can only access their own tasks regardless of client-side manipulation
- **Performance:** React Hook Form minimizes re-renders; Server Components reduce JavaScript bundle; indexed database queries on user_id
- **Developer Experience:** TypeScript throughout prevents runtime errors; modular structure separates authentication, database, and UI concerns

**Main Challenge Solved:**
Next.js 15's dual-context authentication required different Supabase configurations. Solved by creating separate client functions and using middleware to refresh session cookies on every request, ensuring consistent auth state across all routes.

**Result:** A secure, performant task manager with email confirmation, real-time validation, responsive design, and production-ready authentication flow.

---

### Local Setup Instructions
1. Clone the repository
2. Run `npm install`
3. Copy `.env.local.example` to `.env.local`
4. Add Supabase credentials
5. Run SQL migration from `/supabase/migrations/001_create_tasks_table.sql`
6. Run `npm run dev`

---

I look forward to your feedback!

Best regards,  
[Your Name]
