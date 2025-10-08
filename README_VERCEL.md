# LinkedIn Post Builder - Vercel Deployment

## Steps to Deploy on Vercel

1. Push this project to a Git repository (GitHub/GitLab/Bitbucket).

2. Go to [Vercel Dashboard](https://vercel.com/dashboard) → New Project → Import Git Repository.

3. Set Environment Variables in Vercel Settings:

   - OPENAI_API_KEY
   - LINKEDIN_CLIENT_ID
   - LINKEDIN_CLIENT_SECRET
   - LINKEDIN_REDIRECT_URI (must match https://<your-vercel-domain>/api/linkedin-callback)

4. Deploy the project. Vercel auto-detects Next.js and builds the app.

5. Visit https://<your-project-name>.vercel.app to test.

## Notes
- Local testing: create .env.local with same environment variables for localhost.
- OAuth redirect URI must match exactly with LinkedIn App settings.
- Tailwind CSS is included for styling.
