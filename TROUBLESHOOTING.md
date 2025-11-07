# Troubleshooting Guide

Common issues and their solutions when working with the Task Management App.

## Installation Issues

### "npm install" fails or takes too long

**Symptoms:**
- Installation hangs
- Package errors
- Network timeouts

**Solutions:**
1. Clear npm cache:
   \`\`\`bash
   npm cache clean --force
   \`\`\`

2. Delete node_modules and try again:
   \`\`\`bash
   rm -rf node_modules package-lock.json
   npm install
   \`\`\`

3. Try using yarn instead:
   \`\`\`bash
   npm install -g yarn
   yarn install
   \`\`\`

### TypeScript errors after installation

**Symptoms:**
- Red squiggly lines everywhere
- "Cannot find module" errors

**Solutions:**
1. Make sure all dependencies are installed:
   \`\`\`bash
   npm install
   \`\`\`

2. Restart VS Code (important!)
   - Close and reopen VS Code
   - Or: Ctrl+Shift+P → "Reload Window"

3. These errors will disappear once dependencies are installed

## Development Server Issues

### Port 3000 already in use

**Symptoms:**
- Error: "Port 3000 is already in use"

**Solutions:**

**Option 1:** Kill the process using port 3000
- **Windows:**
  \`\`\`bash
  netstat -ano | findstr :3000
  taskkill /PID <PID> /F
  \`\`\`

- **Mac/Linux:**
  \`\`\`bash
  lsof -ti:3000 | xargs kill -9
  \`\`\`

**Option 2:** Use a different port
\`\`\`bash
npm run dev -- -p 3001
\`\`\`
Then access at: http://localhost:3001

### Dev server won't start

**Symptoms:**
- Server crashes immediately
- Build errors

**Solutions:**
1. Check `.env.local` exists and has correct values
2. Make sure Node.js version is 18+:
   \`\`\`bash
   node --version
   \`\`\`
3. Delete `.next` folder and restart:
   \`\`\`bash
   rm -rf .next
   npm run dev
   \`\`\`

## Supabase Connection Issues

### "Cannot connect to Supabase"

**Symptoms:**
- Login doesn't work
- Tasks don't load
- Console errors about Supabase

**Solutions:**

1. **Check environment variables:**
   - Open `.env.local`
   - Verify `NEXT_PUBLIC_SUPABASE_URL` is correct
   - Verify `NEXT_PUBLIC_SUPABASE_ANON_KEY` is correct
   - No extra spaces or quotes needed
   - Should look like:
     \`\`\`
     NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
     NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...very-long-key
     \`\`\`

2. **Restart dev server:**
   - Stop the server (Ctrl+C)
   - Run `npm run dev` again

3. **Check Supabase project status:**
   - Go to Supabase dashboard
   - Make sure project is active (not paused)

### Database migration didn't run

**Symptoms:**
- "relation 'tasks' does not exist"
- Can't create tasks

**Solutions:**
1. Go to Supabase dashboard
2. Click SQL Editor
3. Copy content from `supabase/migrations/001_create_tasks_table.sql`
4. Paste and run in SQL Editor
5. Should see "Success. No rows returned"

### Row Level Security errors

**Symptoms:**
- "new row violates row-level security policy"
- Can't insert/read tasks

**Solutions:**
1. Make sure RLS policies were created (from migration)
2. Check user is authenticated
3. Re-run the migration SQL

## Authentication Issues

### Email confirmation not received

**Symptoms:**
- Signed up but can't sign in
- No email received

**Solutions:**

1. **Check spam folder**
   - Look for email from Supabase
   - Add to safe senders

2. **Wait a few minutes**
   - Sometimes emails are delayed

3. **Disable email confirmation (for testing):**
   - Supabase dashboard
   - Authentication → Settings
   - Find "Enable email confirmations"
   - Toggle OFF (only for development!)

4. **Check email is valid**
   - Use a real email address
   - Not a temporary/disposable email

### Can't sign in after confirming email

**Symptoms:**
- "Invalid login credentials"

**Solutions:**
1. Make sure you confirmed the email
2. Check password is correct (6+ characters)
3. Try signing up again with different email
4. Check browser console for error details

### Stuck in redirect loop

**Symptoms:**
- Page keeps redirecting
- Can't access /tasks or /login

**Solutions:**
1. Clear browser cookies:
   - Chrome: Ctrl+Shift+Delete
   - Select "Cookies" and clear
2. Try incognito/private window
3. Check middleware.ts is correctly set up

## UI/Display Issues

### Styles not loading / looks broken

**Symptoms:**
- No colors
- No styling
- Plain HTML appearance

**Solutions:**
1. Make sure Tailwind is configured:
   - Check `tailwind.config.ts` exists
   - Check `postcss.config.mjs` exists
   - Check `globals.css` has @tailwind directives

2. Restart dev server:
   \`\`\`bash
   npm run dev
   \`\`\`

3. Clear browser cache (Ctrl+Shift+R)

### Page is blank / white screen

**Symptoms:**
- Nothing shows up
- Blank page

**Solutions:**
1. Open browser console (F12)
2. Look for errors
3. Common fixes:
   - Restart dev server
   - Clear browser cache
   - Check `.env.local` exists

## Task Management Issues

### Tasks not showing up

**Symptoms:**
- Created task but don't see it
- Empty task list

**Solutions:**
1. Check browser console for errors
2. Verify RLS policies are set up
3. Make sure you're signed in
4. Try refreshing the page
5. Check Supabase Table Editor to see if task was created

### Can't delete tasks

**Symptoms:**
- Delete button doesn't work
- Task reappears after delete

**Solutions:**
1. Check console for errors
2. Verify RLS DELETE policy exists
3. Make sure task belongs to your user

### Tasks from other users showing up

**Symptoms:**
- Seeing tasks you didn't create
- Security issue!

**Solutions:**
1. This shouldn't happen - RLS policies should prevent it
2. Re-run the migration to set up RLS:
   - Delete the tasks table in Supabase
   - Re-run migration SQL
3. If persists, check RLS policies in Supabase

## Deployment Issues

### Build fails on Vercel

**Symptoms:**
- Deployment fails
- Build errors in Vercel logs

**Common Errors:**

**"Missing environment variables"**
- Add them in Vercel dashboard
- Settings → Environment Variables
- Add both:
  - `NEXT_PUBLIC_SUPABASE_URL`
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY`

**"Type error" or "Build error"**
- Check if code builds locally:
  \`\`\`bash
  npm run build
  \`\`\`
- Fix any TypeScript errors
- Commit and push again

**"Module not found"**
- Make sure package.json is committed
- Check all imports are correct
- Verify all files are pushed to GitHub

### Deployed app shows errors

**Symptoms:**
- Works locally but not on Vercel
- 500 errors on deployed app

**Solutions:**
1. Check Vercel deployment logs
2. Verify environment variables are set
3. Check browser console on deployed site
4. Make sure Supabase URL is accessible

### App deployed but features don't work

**Symptoms:**
- Can't sign in on deployed version
- Database operations fail

**Solutions:**
1. **Check environment variables:**
   - Vercel dashboard → Settings → Environment Variables
   - Must be set for Production environment
   - Redeploy after adding variables

2. **Check Supabase allowed URLs:**
   - Supabase dashboard → Authentication → URL Configuration
   - Add your Vercel URL to allowed redirect URLs

## Git/GitHub Issues

### Can't push to GitHub

**Symptoms:**
- "Permission denied"
- "Authentication failed"

**Solutions:**

1. **Make sure remote is set:**
   \`\`\`bash
   git remote -v
   \`\`\`

2. **If using HTTPS, authenticate:**
   - Use Personal Access Token, not password
   - GitHub → Settings → Developer settings → Personal access tokens

3. **Or use SSH:**
   - Set up SSH key for GitHub
   - Use SSH remote URL

### Large files preventing push

**Symptoms:**
- "file is too large"
- Push rejected

**Solutions:**
1. Make sure node_modules is in .gitignore
2. Don't commit .next folder
3. Check .gitignore is working:
   \`\`\`bash
   git status
   \`\`\`
   Should not show node_modules or .next

## General Debugging Tips

### How to debug effectively

1. **Check browser console (F12):**
   - Look for red errors
   - Read error messages carefully

2. **Check terminal output:**
   - Look for error messages
   - Read stack traces

3. **Check Supabase logs:**
   - Supabase dashboard → Logs
   - Look for failed queries

4. **Isolate the problem:**
   - Does it work locally?
   - Does it work deployed?
   - When did it break?
   - What changed?

5. **Search for errors:**
   - Copy error message
   - Google it
   - Check Stack Overflow

### Still stuck?

1. **Read the documentation:**
   - README.md
   - SETUP_GUIDE.md
   - Official docs (Next.js, Supabase)

2. **Check the code:**
   - Review your changes
   - Compare with working version
   - Check for typos

3. **Start fresh:**
   - Delete .next folder
   - Delete node_modules
   - Run npm install
   - Restart everything

4. **Ask for help:**
   - Provide specific error messages
   - Describe what you tried
   - Share relevant code
   - Include screenshots if helpful

## Useful Commands

### Reset everything locally
\`\`\`bash
# Stop dev server (Ctrl+C)
rm -rf node_modules .next
npm install
npm run dev
\`\`\`

### Check environment
\`\`\`bash
node --version    # Should be 18+
npm --version     # Should be 9+
git --version     # Any recent version
\`\`\`

### View environment variables (debugging)
Add to your page temporarily:
\`\`\`typescript
console.log('Supabase URL:', process.env.NEXT_PUBLIC_SUPABASE_URL)
\`\`\`

### Test Supabase connection
In browser console (F12):
\`\`\`javascript
fetch('YOUR_SUPABASE_URL/rest/v1/')
  .then(r => r.json())
  .then(console.log)
\`\`\`

---

**Remember:** Most issues are caused by:
1. Missing environment variables
2. Not running the migration
3. Not restarting the dev server
4. Typos in code or config
5. Browser cache

Always try the simple fixes first! 🔧
