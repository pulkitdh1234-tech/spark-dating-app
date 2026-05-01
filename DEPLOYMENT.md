# Deployment Guide

## Recommended: Vercel

### 1. Push this project to GitHub
Create a GitHub repository and upload this project folder.

### 2. Import the repo into Vercel
- Go to Vercel
- Click `Add New Project`
- Import your GitHub repository

### 3. Set build settings
Use these values:

- Framework Preset: `Vite`
- Build Command: `npm run build`
- Output Directory: `dist`

### 4. Add environment variables in Vercel
Add:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Use the same values as your local `.env`.

### 5. Deploy
Click deploy. Vercel will give you a public URL like:

`https://your-app-name.vercel.app`

## Supabase settings after deploy

In Supabase Auth URL settings, add:

- your Vercel production URL
- your preview URL if needed
- your local URL like `http://localhost:5173`

Recommended values:

- Site URL: your production Vercel URL
- Redirect URLs: include local and production URLs

## Final go-live checklist

1. Run the SQL in `SUPABASE_SETUP.md`
2. Put real Supabase keys in local `.env`
3. Add the same keys in Vercel environment variables
4. Deploy on Vercel
5. Add the deployed URL in Supabase Auth settings
6. Test sign up, profile creation, like, mutual match, and chat with two accounts

## Alternative: Netlify

If you prefer Netlify, use:

- Build command: `npm run build`
- Publish directory: `dist`

And add the same two environment variables there.
