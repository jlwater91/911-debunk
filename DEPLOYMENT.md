# Deployment Instructions

## Quick Start

Your project is now configured for deployment to Vercel and GitHub!

## Step 1: Initialize Git Repository (if not already done)

```bash
cd c:\Users\jlwal\Documents\repos\911-debunk

# Initialize git
git init

# Add all files
git add .

# Commit the changes
git commit -m "Initial commit: September 11 Forensic Evidence Archive"
```

## Step 2: Connect to GitHub Repository

You've already created the repository at https://github.com/jlwater91/911-debunk.git

```bash
# Add the remote
git remote add origin https://github.com/jlwater91/911-debunk.git

# Push to GitHub
git branch -M main
git push -u origin main
```

If you get an authentication error, you may need to use a Personal Access Token:
1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Generate a new token with 'repo' permissions
3. Use the token as your password when pushing

## Step 3: Deploy to Vercel

### Option A: Via Vercel Website (Recommended)

1. Go to https://vercel.com
2. Sign up/Login (use your GitHub account for easy integration)
3. Click "Add New..." → "Project"
4. Import your `jlwater91/911-debunk` repository
5. Vercel will auto-detect the configuration from `vercel.json`
6. Click "Deploy"
7. Wait ~30 seconds for deployment to complete
8. Your site will be live at `https://911-debunk-[random].vercel.app`

### Option B: Via Vercel CLI

```bash
# Install Vercel CLI globally
npm install -g vercel

# Login to Vercel
vercel login

# Deploy to production
cd c:\Users\jlwal\Documents\repos\911-debunk
vercel --prod
```

## Step 4: Custom Domain (Optional)

In Vercel dashboard:
1. Go to your project settings
2. Click "Domains"
3. Add your custom domain
4. Follow DNS configuration instructions

## Files Created

- ✅ `index.html` - Main application with interactive features
- ✅ `vercel.json` - Vercel deployment configuration
- ✅ `package.json` - Project metadata
- ✅ `.gitignore` - Git ignore rules
- ✅ `README.md` - Project documentation
- ✅ `DEPLOYMENT.md` - This file

## Automatic Deployments

Once connected to Vercel:
- Every push to `main` branch will automatically deploy to production
- Pull requests will get preview deployments
- No manual deployment needed!

## Troubleshooting

**Issue:** Git push fails with authentication error
**Solution:** Use GitHub Personal Access Token or SSH key

**Issue:** Vercel deployment fails
**Solution:** Check that `index.html` exists in the repository root

**Issue:** Page shows 404
**Solution:** Verify `vercel.json` routes configuration

## Testing Locally

Simply open `index.html` in your browser. All dependencies are loaded via CDN:
- Tailwind CSS
- Chart.js

No local server or build process required!

## Support

- Vercel Docs: https://vercel.com/docs
- GitHub Docs: https://docs.github.com

## Next Steps

After deployment:
1. Test all interactive features (myth toggles, smooth scrolling)
2. Verify responsive design on mobile devices
3. Share the URL!

