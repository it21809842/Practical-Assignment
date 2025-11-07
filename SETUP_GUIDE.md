# Complete Setup Guide for Beginners

This guide assumes you're starting from scratch. Follow each step carefully!

## Part 1: Install Required Software

### 1. Install Node.js
- Go to [nodejs.org](https://nodejs.org/)
- Download the LTS version (recommended)
- Run the installer
- Accept all defaults
- Verify installation:
  \`\`\`bash
  node --version
  npm --version
  \`\`\`

### 2. Install Git
- Go to [git-scm.com](https://git-scm.com/)
- Download and install
- Verify installation:
  \`\`\`bash
  git --version
  \`\`\`

### 3. Install VS Code (Recommended)
- Go to [code.visualstudio.com](https://code.visualstudio.com/)
- Download and install
- Recommended extensions:
  - ESLint
  - Prettier
  - Tailwind CSS IntelliSense

## Part 2: Set Up Accounts

### 1. Create GitHub Account
- Go to [github.com](https://github.com/)
- Sign up for free
- Verify your email

### 2. Create Supabase Account
- Go to [supabase.com](https://supabase.com/)
- Sign up with GitHub (easiest)
- Verify your email

### 3. Create Vercel Account
- Go to [vercel.com](https://vercel.com/)
- Sign up with GitHub (easiest)

## Part 3: Set Up Supabase Database

### 1. Create a New Project
1. Log in to [Supabase Dashboard](https://app.supabase.com/)
2. Click "New Project"
3. Fill in details:
   - **Name:** task-management-app
   - **Database Password:** Create a strong password (save it!)
   - **Region:** Choose closest to you
   - **Pricing Plan:** Free
4. Click "Create new project"
5. Wait 2-3 minutes for setup

### 2. Run Database Migration
1. In your project dashboard, find the left sidebar
2. Click **SQL Editor**
3. Click "New query"
4. Open your project folder on your computer
5. Navigate to `supabase/migrations/001_create_tasks_table.sql`
6. Copy all the content
7. Paste it into the SQL Editor
8. Click "Run" (or press Ctrl/Cmd + Enter)
9. You should see "Success. No rows returned"

### 3. Get Your Credentials
1. In Supabase dashboard, click **Settings** (gear icon)
2. Click **API**
3. You'll see:
   - **Project URL** - Copy this
   - **Project API keys** - Copy the `anon` `public` key
4. Keep these safe - you'll need them!

## Part 4: Set Up the Project Locally

### 1. Navigate to Project Folder
Open PowerShell or Command Prompt:
\`\`\`bash
cd C:\Desktop\TaskAssignmnet
\`\`\`

### 2. Install Dependencies
\`\`\`bash
npm install
\`\`\`
This will take 2-3 minutes. It installs all required packages.

### 3. Create Environment File
1. In the project folder, you'll see `.env.local.example`
2. Create a copy and name it `.env.local`
3. Open `.env.local` in a text editor
4. Replace the values:
   \`\`\`
   NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-long-key-here
   \`\`\`
5. Save the file

### 4. Run the Development Server
\`\`\`bash
npm run dev
\`\`\`

### 5. Open in Browser
- Open your browser
- Go to: `http://localhost:3000`
- You should see the login page!

## Part 5: Test the Application

### 1. Sign Up
1. Click "Don't have an account? Sign up"
2. Enter your email (use a real one!)
3. Create a password (minimum 6 characters)
4. Click "Sign up"
5. Check your email for confirmation link
6. Click the confirmation link

### 2. Sign In
1. Go back to `http://localhost:3000/login`
2. Enter your email and password
3. Click "Sign in"
4. You should see the Tasks page!

### 3. Create Tasks
1. Type a task in the input field
2. Click "Add Task"
3. Your task appears below
4. Try adding multiple tasks

### 4. Manage Tasks
1. Click the checkbox to mark complete
2. Click "Delete" to remove a task
3. Create a few more tasks to test

### 5. Sign Out and In Again
1. Click "Sign Out"
2. Sign in again
3. Your tasks should still be there!

## Part 6: Push to GitHub

### 1. Create a New Repository
1. Go to [github.com](https://github.com/)
2. Click the "+" icon → "New repository"
3. Name it: `task-management-app`
4. Keep it public
5. **Do NOT** initialize with README (we have one)
6. Click "Create repository"

### 2. Push Your Code
In your project folder (PowerShell/Command Prompt):
\`\`\`bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/task-management-app.git
git push -u origin main
\`\`\`

Replace `YOUR_USERNAME` with your GitHub username!

## Part 7: Deploy to Vercel

### 1. Import Project
1. Go to [vercel.com/dashboard](https://vercel.com/dashboard)
2. Click "Add New..." → "Project"
3. Find your repository in the list
4. Click "Import"

### 2. Configure
1. **Framework Preset:** Next.js (should be auto-detected)
2. Click "Environment Variables"
3. Add first variable:
   - **Name:** `NEXT_PUBLIC_SUPABASE_URL`
   - **Value:** Your Supabase URL
   - Click "Add"
4. Add second variable:
   - **Name:** `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - **Value:** Your Supabase anon key
   - Click "Add"

### 3. Deploy
1. Click "Deploy"
2. Wait 2-3 minutes
3. You'll see "Congratulations!" with a URL
4. Click the URL to view your live app!

### 4. Test Live App
1. Sign up with a new account (or same email)
2. Confirm email
3. Sign in
4. Create tasks
5. Test all features

## Part 8: Submit Your Work

Prepare your submission with:

1. **Vercel URL:** Your live app URL from Vercel (e.g., `https://task-management-app-xxx.vercel.app`)

2. **GitHub Repository:** Your GitHub repo URL (e.g., `https://github.com/YOUR_USERNAME/task-management-app`)

3. **Note about your approach:**
   \`\`\`
   I built this task management app using:
   - Next.js 15 with App Router for modern React development
   - Supabase for authentication and database (Backend-as-a-Service)
   - Row Level Security policies to ensure users only see their own tasks
   - React Hook Form for efficient form handling and validation
   - Tailwind CSS for responsive, modern UI design
   
   The app is fully functional with create, read, update, and delete operations
   for tasks, with a clean and intuitive user interface.
   \`\`\`

## Common Issues and Solutions

### Issue: "npm install" fails
- **Solution:** Make sure Node.js is installed
- Try: `npm cache clean --force` then `npm install` again

### Issue: Port 3000 already in use
- **Solution:** Kill the process using port 3000
- Or use: `npm run dev -- -p 3001` (runs on port 3001)

### Issue: Can't connect to Supabase
- **Solution:** Check `.env.local` file
- Make sure there are no extra spaces
- Restart the dev server

### Issue: Email confirmation not received
- **Solution:** Check spam folder
- Wait a few minutes
- For testing, disable email confirmation in Supabase:
  - Authentication → Settings → Enable "Disable email confirmations"

### Issue: Build fails on Vercel
- **Solution:** Check environment variables
- Make sure both variables are added
- Redeploy

## Next Steps

Congratulations! You now have a fully functional task management app! 🎉

Optional improvements you could make:
- Add due dates to tasks
- Add task categories/tags
- Add task priority levels
- Add dark mode toggle
- Add task search functionality
- Add task editing (not just create/delete)

## Getting Help

If you're stuck:
1. Check the error message carefully
2. Google the error message
3. Check the documentation:
   - [Next.js Docs](https://nextjs.org/docs)
   - [Supabase Docs](https://supabase.com/docs)
   - [Vercel Docs](https://vercel.com/docs)
4. Ask for help with specific error messages

Good luck! 🚀
