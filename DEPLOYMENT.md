# Step-by-Step Setup & Deployment Guide

This guide will walk you through setting up and deploying your Pastebin Lite application from scratch.

## 📋 Table of Contents
1. [Prerequisites](#prerequisites)
2. [Local Setup](#local-setup)
3. [Testing Locally](#testing-locally)
4. [Deploying to Vercel](#deploying-to-vercel)
5. [Verifying Deployment](#verifying-deployment)
6. [Running Tests](#running-tests)
7. [Troubleshooting](#troubleshooting)

---

## 1. Prerequisites

Before starting, ensure you have:

- ✅ **Node.js 18+** installed ([Download](https://nodejs.org/))
- ✅ **Git** installed ([Download](https://git-scm.com/))
- ✅ **GitHub account** ([Sign up](https://github.com/))
- ✅ **Vercel account** ([Sign up](https://vercel.com/signup))
- ✅ A code editor (VS Code recommended)

### Verify Prerequisites

```bash
# Check Node.js version (should be 18+)
node --version

# Check Git
git --version

# Check npm
npm --version
```

---

## 2. Local Setup

### Step 2.1: Upload to GitHub

1. **Create a new repository on GitHub**
   - Go to [github.com/new](https://github.com/new)
   - Name it `pastebin-lite`
   - Set it to **Public**
   - Do NOT initialize with README (we already have one)
   - Click "Create repository"

2. **Extract and navigate to the project**
   ```bash
   # Extract the zip file you downloaded
   cd pastebin-lite
   ```

3. **Initialize Git and push to GitHub**
   ```bash
   # Initialize git repository
   git init
   
   # Add all files
   git add .
   
   # Commit files
   git commit -m "Initial commit: Pastebin Lite application"
   
   # Add your GitHub repository as remote (replace YOUR_USERNAME)
   git remote add origin https://github.com/YOUR_USERNAME/pastebin-lite.git
   
   # Push to GitHub
   git branch -M main
   git push -u origin main
   ```

### Step 2.2: Set Up Vercel KV (Database)

Before running locally, you need to set up the database:

1. **Log in to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign in with your GitHub account

2. **Create a KV Database**
   - Go to [Storage](https://vercel.com/dashboard/stores)
   - Click "Create Database"
   - Select "KV" (Redis)
   - Name it `pastebin-kv`
   - Select a region close to you
   - Click "Create"

3. **Get your KV credentials**
   - After creation, go to the `.env.local` tab
   - Copy the credentials shown

### Step 2.3: Configure Local Environment

1. **Create `.env.local` file**
   ```bash
   # Copy the example file
   cp .env.local.example .env.local
   ```

2. **Edit `.env.local`** with your text editor
   - Replace `your_kv_url_here` with your actual KV URL
   - Replace `your_kv_token_here` with your actual KV token

   Example:
   ```env
   KV_REST_API_URL=https://your-kv-instance.kv.vercel-storage.com
   KV_REST_API_TOKEN=your_actual_token_here
   TEST_MODE=0
   ```

### Step 2.4: Install Dependencies

```bash
# Install all required packages
npm install
```

This will install:
- Next.js framework
- React
- TypeScript
- Vercel KV client
- Testing libraries (Vitest)

---

## 3. Testing Locally

### Step 3.1: Start Development Server

```bash
npm run dev
```

You should see:
```
▲ Next.js 14.2.3
- Local:        http://localhost:3000
- Ready in 2.1s
```

### Step 3.2: Test the Application

1. **Open your browser**
   - Navigate to [http://localhost:3000](http://localhost:3000)
   - You should see the Pastebin Lite home page

2. **Create a test paste**
   - Enter some text in the textarea
   - Optionally set TTL and max views
   - Click "Create Paste"
   - You should get a shareable URL

3. **View the paste**
   - Click on the generated URL
   - You should see your paste content

4. **Test the API**
   ```bash
   # Test health check
   curl http://localhost:3000/api/healthz
   # Should return: {"ok":true}
   
   # Create a paste via API
   curl -X POST http://localhost:3000/api/pastes \
     -H "Content-Type: application/json" \
     -d '{"content":"API test paste","max_views":5}'
   
   # Get a paste (replace ID with actual ID from above)
   curl http://localhost:3000/api/pastes/YOUR_PASTE_ID
   ```

---

## 4. Deploying to Vercel

### Step 4.1: Connect Repository to Vercel

1. **Go to Vercel Dashboard**
   - Visit [vercel.com/new](https://vercel.com/new)
   - Click "Add New..." → "Project"

2. **Import Git Repository**
   - Select your GitHub account
   - Find `pastebin-lite` repository
   - Click "Import"

3. **Configure Project**
   - **Framework Preset**: Next.js (auto-detected)
   - **Root Directory**: ./
   - **Build Command**: `npm run build` (auto-detected)
   - **Output Directory**: .next (auto-detected)
   - Leave everything else as default

### Step 4.2: Connect KV Database

1. **In the Vercel project settings**
   - Go to "Storage" tab
   - Click "Connect Store"
   - Select your `pastebin-kv` database
   - Click "Connect"

   ✅ This automatically adds the KV environment variables to your deployment!

### Step 4.3: Add TEST_MODE Variable (Optional)

If you want to run automated tests:

1. Go to "Settings" → "Environment Variables"
2. Add a new variable:
   - **Name**: `TEST_MODE`
   - **Value**: `1`
   - **Environment**: Production
3. Click "Save"

### Step 4.4: Deploy

1. **Click "Deploy"**
   - Vercel will build and deploy your application
   - This takes about 1-2 minutes

2. **Wait for deployment to complete**
   - You'll see a success screen with your deployment URL
   - Example: `https://pastebin-lite-abc123.vercel.app`

---

## 5. Verifying Deployment

### Step 5.1: Test Your Live Application

1. **Visit your deployment URL**
   - Open the URL provided by Vercel
   - Test creating and viewing pastes

2. **Test API endpoints**
   ```bash
   # Replace YOUR_APP_URL with your actual Vercel URL
   
   # Health check
   curl https://YOUR_APP_URL.vercel.app/api/healthz
   
   # Create paste
   curl -X POST https://YOUR_APP_URL.vercel.app/api/pastes \
     -H "Content-Type: application/json" \
     -d '{"content":"Deployed paste test","ttl_seconds":3600}'
   ```

### Step 5.2: Check Deployment Logs

1. In Vercel dashboard, click on your deployment
2. Go to "Deployments" tab
3. Click on the latest deployment
4. Check "Runtime Logs" for any errors

---

## 6. Running Tests

### Step 6.1: Run Unit Tests

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run in watch mode (for development)
npm run test:watch
```

### Step 6.2: Run Integration Tests Against Local

```bash
# Terminal 1: Start server
npm run dev

# Terminal 2: Run tests
BASE_URL=http://localhost:3000 npm test
```

### Step 6.3: Run Integration Tests Against Deployed App

```bash
BASE_URL=https://your-app.vercel.app npm test
```

---

## 7. Troubleshooting

### Problem: "Module not found" errors

**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Problem: Local server won't start

**Solution:**
1. Check if port 3000 is already in use:
   ```bash
   # On Mac/Linux
   lsof -i :3000
   
   # On Windows
   netstat -ano | findstr :3000
   ```

2. Kill the process or use a different port:
   ```bash
   PORT=3001 npm run dev
   ```

### Problem: "KV connection failed" or health check returns `{"ok":false}`

**Solution:**
1. Verify your `.env.local` has correct credentials
2. Check if your KV database is active in Vercel dashboard
3. Try regenerating the KV token

### Problem: Deployment fails on Vercel

**Solution:**
1. Check build logs in Vercel dashboard
2. Ensure all environment variables are set
3. Verify KV database is connected
4. Try redeploying:
   ```bash
   # Push a small change to trigger redeploy
   git commit --allow-empty -m "Trigger redeploy"
   git push
   ```

### Problem: Tests failing

**Solution:**
1. Make sure server is running (for integration tests)
2. Check that TEST_MODE is set to 1 for deterministic time tests
3. Verify KV database is accessible
4. Run tests with verbose output:
   ```bash
   npm test -- --reporter=verbose
   ```

### Problem: Pastes not persisting across requests

**Solution:**
- This indicates KV is not properly connected
- Verify environment variables in Vercel
- Check that you're using Vercel KV, not in-memory storage

---

## 📝 Quick Command Reference

```bash
# Development
npm run dev              # Start development server
npm run build            # Build for production
npm start                # Start production server

# Testing
npm test                 # Run all tests
npm run test:watch       # Run tests in watch mode
npm run test:coverage    # Run tests with coverage report

# Git
git status               # Check status
git add .                # Stage all changes
git commit -m "message"  # Commit changes
git push                 # Push to GitHub
```

---

## 🎉 Success Checklist

Before submitting your assignment, verify:

- ✅ Application runs locally without errors
- ✅ Application is deployed on Vercel
- ✅ Health check endpoint returns `{"ok":true}`
- ✅ Can create pastes via UI and API
- ✅ Can view pastes via URL
- ✅ TTL expiry works (test with small TTL like 10 seconds)
- ✅ View limits work (test with max_views=1)
- ✅ GitHub repository is public
- ✅ README.md is complete and accurate
- ✅ No sensitive credentials in repository
- ✅ All tests pass locally

---

## 📤 Submission

When you're ready to submit:

1. **Your deployed URL**: `https://your-app.vercel.app`
2. **Your GitHub repository**: `https://github.com/YOUR_USERNAME/pastebin-lite`
3. **Notes**: Any important decisions or issues you encountered

---

## 🆘 Getting Help

If you're stuck:

1. Check this guide thoroughly
2. Review the error messages carefully
3. Check Vercel deployment logs
4. Verify all environment variables are set
5. Try the troubleshooting steps above

---

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel KV Documentation](https://vercel.com/docs/storage/vercel-kv)
- [Vercel Deployment Guide](https://vercel.com/docs/deployments/overview)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

---

**Good luck with your assignment! 🚀**
