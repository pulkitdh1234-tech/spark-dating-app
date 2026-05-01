# Spark Chat (Dating + Flirting UI)

A dating-style React + Vite app with two working layers:
- Demo mode out of the box with seeded chat messages and bot replies
- Live mode with Supabase auth, discovery, matches, and real person-to-person chat

## Features
- Email/password auth with Supabase
- Persistent user profiles stored in Supabase
- Discovery feed with like/pass actions
- Mutual matches before chat unlocks
- Real-time private chat per match
- Custom display name, mood, and accent color
- Works locally even before backend setup
- Responsive layout optimized for mobile and desktop
- Warm, playful visual theme

## Setup

1. Install dependencies:

```bash
npm install
```

2. Add environment variables:

```bash
cp .env.example .env
```

Fill in the Supabase values in `.env`.

3. Optional but recommended: create the Supabase auth/profile/chat schema

Open `SUPABASE_SETUP.md` and run the SQL in your Supabase project.

4. Start the app:

```bash
npm run dev
```

## Real Launch Checklist
- Put real Supabase keys into `.env`
- Run the full SQL in `SUPABASE_SETUP.md`
- Test with two separate accounts
- Deploy the frontend to Vercel, Netlify, or another static host
- Add your deployed URL to Supabase Auth site/redirect settings
- Keep email confirmation enabled before public launch

## Deployment
See `DEPLOYMENT.md` for the exact Vercel and Netlify steps.

## Notes
- Without Supabase keys, the app runs in demo mode and stores local room history in the browser.
- With Supabase enabled, users sign in, complete a profile, discover people, match, and then chat privately.
- The built-in bot is demo-only and does not reply in live mode.
