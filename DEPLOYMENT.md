# Deployment Guide

This guide will walk you through deploying your Task Management App to Vercel.

## Prerequisites Checklist

- [ ] GitHub account created
- [ ] Vercel account created (can sign up with GitHub)
- [ ] Supabase project set up with database migration run
- [ ] Code pushed to GitHub repository
- [ ] Environment variables ready (Supabase URL and Anon Key)

## Step-by-Step Deployment

### 1. Prepare Your Repository

First, ensure your code is on GitHub:

\`\`\`bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit your changes
git commit -m "Initial commit - Task Management App"

# Create a new repository on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
\`\`\`

### 2. Deploy to Vercel

#### Method 1: Vercel Dashboard (Recommended for beginners)

1. **Go to Vercel:**
   - Visit [vercel.com](https://vercel.com)
   - Click "Sign Up" (use your GitHub account)

2. **Import Project:**
   - Click "Add New..." → "Project"
   - Click "Import Git Repository"
   - Select your repository from the list
   - If you don't see it, click "Adjust GitHub App Permissions"

3. **Configure Project:**
   - **Framework Preset:** Next.js (auto-detected)
   - **Root Directory:** `./` (default)
   - **Build Command:** `npm run build` (default)
   - **Output Directory:** `.next` (default)

4. **Add Environment Variables:**
   - Click "Environment Variables"
   - Add the following:
     - **Key:** `NEXT_PUBLIC_SUPABASE_URL`
     - **Value:** Your Supabase project URL
     - Click "Add"
     
     - **Key:** `NEXT_PUBLIC_SUPABASE_ANON_KEY`
     - **Value:** Your Supabase anon key
     - Click "Add"

5. **Deploy:**
   - Click "Deploy"
   - Wait for the build to complete (2-3 minutes)
   - Once done, you'll get a production URL!

#### Method 2: Vercel CLI

\`\`\`bash
# Install Vercel CLI globally
npm install -g vercel

# Login to Vercel
vercel login

# Deploy (run from project root)
vercel

# Follow the prompts:
# - Set up and deploy? Yes
# - Which scope? Choose your account
# - Link to existing project? No
# - What's your project's name? task-management-app
# - In which directory is your code located? ./
# - Want to override settings? No

# Add environment variables
vercel env add NEXT_PUBLIC_SUPABASE_URL
# Paste your Supabase URL when prompted

vercel env add NEXT_PUBLIC_SUPABASE_ANON_KEY
# Paste your Supabase anon key when prompted

# Deploy to production
vercel --prod
\`\`\`

### 3. Verify Deployment

1. **Visit your deployed URL**
   - Vercel will provide a URL like: `https://task-management-app-xxx.vercel.app`
   - Open it in your browser

2. **Test the application:**
   - Sign up with a new account
   - Confirm email (check spam folder)
   - Sign in
   - Create a task
   - Mark it as completed
   - Delete it
   - Sign out

### 4. Configure Custom Domain (Optional)

If you have a custom domain:

1. Go to your project in Vercel Dashboard
2. Click "Settings" → "Domains"
3. Add your domain
4. Follow the DNS configuration instructions

## Post-Deployment Checklist

- [ ] App loads successfully at Vercel URL
- [ ] Sign up works and sends confirmation email
- [ ] Sign in works after email confirmation
- [ ] Tasks can be created
- [ ] Tasks can be marked as completed
- [ ] Tasks can be deleted
- [ ] Each user only sees their own tasks
- [ ] Sign out works properly

## Troubleshooting

### Build Fails

**Error: "Environment variables not found"**
- Solution: Add environment variables in Vercel dashboard
- Go to Project Settings → Environment Variables
- Add both Supabase credentials

**Error: "Module not found"**
- Solution: Ensure all dependencies are in package.json
- Run `npm install` locally to verify
- Commit and push changes

### App Deployed but Not Working

**Issue: White screen or errors**
- Check Vercel deployment logs
- Verify environment variables are set correctly
- Check browser console for errors

**Issue: Can't sign in**
- Verify Supabase credentials are correct
- Check that Supabase project is active
- Ensure email confirmation is handled

**Issue: Tasks not showing**
- Verify database migration was run in Supabase
- Check RLS policies are active
- Look at browser network tab for failed requests

## Continuous Deployment

Vercel automatically redeploys when you push to GitHub:

\`\`\`bash
# Make changes to your code
# Then commit and push:
git add .
git commit -m "Your commit message"
git push

# Vercel will automatically deploy the changes
\`\`\`

## Environment Variables for Different Environments

Vercel supports different environments:
- **Production:** Used for the main deployment
- **Preview:** Used for pull requests and branch deployments
- **Development:** Not used by Vercel, only local `.env.local`

You can set different values for each environment in the Vercel dashboard.

## Monitoring and Analytics

1. **View Deployment Logs:**
   - Go to your project in Vercel
   - Click on a deployment
   - View build and runtime logs

2. **Analytics:**
   - Vercel provides free analytics
   - View visitor data in the Analytics tab

## Support

If you encounter issues:
1. Check Vercel deployment logs
2. Review Supabase logs
3. Check browser console
4. Consult documentation:
   - [Vercel Documentation](https://vercel.com/docs)
   - [Next.js Deployment](https://nextjs.org/docs/deployment)
   - [Supabase Documentation](https://supabase.com/docs)

---

**Congratulations! Your app is now live! 🎉**
