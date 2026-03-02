# Vercel Deployment Guide

## Quick Fix for Missing Environment Variables Error

If you're seeing the error: `Missing Supabase environment variables: NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY`

### Solution

1. Go to your Vercel project dashboard: https://vercel.com/dashboard
2. Select your project
3. Go to **Settings** → **Environment Variables**
4. Add the following required variables:

#### Required Supabase Variables
- `NEXT_PUBLIC_SUPABASE_URL` - Your Supabase project URL (found in Supabase Dashboard → Settings → API)
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Your Supabase anonymous key (found in Supabase Dashboard → Settings → API)
- `NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY` - Your Supabase service role key (found in Supabase Dashboard → Settings → API)
- `SUPABASE_STORAGE_BUCKET` - Your Supabase storage bucket name

#### Important Notes
- Make sure to enable these variables for **Production**, **Preview**, and **Development** environments
- After adding variables, **redeploy** your application
- The `NEXT_PUBLIC_` prefix means these variables are exposed to the browser - only use safe keys (anon key is safe, service role key should NOT have `NEXT_PUBLIC_` prefix for security)

### Complete Environment Variables List

For a full list of all environment variables needed, see the README.md file.

### After Adding Variables

1. Save all environment variables in Vercel
2. Go to the **Deployments** tab
3. Click the three dots (⋯) on the latest deployment
4. Click **Redeploy**

The deployment should now succeed without the environment variable error.
