This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

```bash
yarn install

yarn dev:workspace

yarn dev:superadmin
```

## Environment Variables

This project requires several environment variables to function properly. Create a `.env.local` file in the root directory with the following variables:

### Required Supabase Variables
- `NEXT_PUBLIC_SUPABASE_URL` - Your Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Your Supabase anonymous key
- `NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY` - Your Supabase service role key (for server-side operations)
- `SUPABASE_STORAGE_BUCKET` - Your Supabase storage bucket name

### Optional Application Variables
- `NEXT_PUBLIC_APP_URL` - Your application URL (defaults to `http://localhost:3001`)

### WhatsApp API Variables (Required for WhatsApp features)
- `WHATSAPP_API_URL` - WhatsApp API URL (defaults to `https://graph.facebook.com/v18.0`)
- `WHATSAPP_PHONE_NUMBER_ID` - Your WhatsApp phone number ID
- `WHATSAPP_APP_ID` - Your WhatsApp app ID
- `WHATSAPP_APP_SECRET` - Your WhatsApp app secret
- `WHATSAPP_FALLBACK_TOKEN` - Your WhatsApp fallback access token

### Google OAuth Variables (Required for Google Calendar integration)
- `GOOGLE_CLIENT_ID` - Your Google OAuth client ID
- `GOOGLE_CLIENT_SECRET` - Your Google OAuth client secret
- `GOOGLE_REDIRECT_URI` - Your Google OAuth redirect URI

### Zoom OAuth Variables (Required for Zoom integration)
- `ZOOM_CLIENT_ID` - Your Zoom OAuth client ID
- `ZOOM_CLIENT_SECRET` - Your Zoom OAuth client secret
- `ZOOM_REDIRECT_URI` - Your Zoom OAuth redirect URI

## Vercel Deployment

To deploy this project on Vercel, follow these steps:

### 1. Push your code to GitHub/GitLab/Bitbucket

### 2. Import your project to Vercel
- Go to [Vercel Dashboard](https://vercel.com/dashboard)
- Click "Add New Project"
- Import your repository

### 3. Configure Environment Variables in Vercel
After importing, go to your project settings → Environment Variables and add all the required environment variables listed above.

**Important:** Make sure to set these variables for all environments (Production, Preview, and Development):
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_STORAGE_BUCKET`
- `NEXT_PUBLIC_APP_URL` (set this to your Vercel deployment URL, e.g., `https://your-app.vercel.app`)
- All WhatsApp, Google, and Zoom variables if you're using those features

### 4. Update Redirect URIs
After deploying, update the redirect URIs in your OAuth providers (Google, Zoom) to match your Vercel deployment URL:
- Google: `https://your-app.vercel.app/api/integrations/google/callback`
- Zoom: `https://your-app.vercel.app/api/integrations/zoom/callback`

### 5. Deploy
Vercel will automatically deploy your project. If you encounter the error "Missing Supabase environment variables", ensure all required variables are set in the Vercel dashboard.

### Troubleshooting

If you see the error: `Missing Supabase environment variables: NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY`

1. Go to your Vercel project settings
2. Navigate to "Environment Variables"
3. Verify that `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are set
4. Make sure they're enabled for the correct environment (Production, Preview, Development)
5. Redeploy your application after adding/updating variables
