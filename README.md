# KoreanEasy Pro — Team Oreo

## Deploy to Vercel
1. Upload/commit `index.html`, `package.json`, and `api/explain.js` to the root of your GitHub repository.
2. In Vercel, import the repository. Framework Preset: **Other**. Root Directory: `./`.
3. Leave Build Command and Output Directory empty.
4. In Vercel → Project Settings → Environment Variables, add:
   - `GEMINI_API_KEY` = your Google AI Studio API key (secret; never put it in HTML or GitHub)
   - `GEMINI_MODEL` = `gemini-3.8-flash` (optional; this is the default)
5. Redeploy after adding/changing environment variables.

## Features
- Modern animated responsive design
- Light / dark / automatic theme
- Live Korea Standard Time clock
- 14 output languages
- AI explanation, important actions/deadlines, vocabulary and quiz
- Local notification history (stored in this browser only)
- Official Joongbu University SSO link

## SMS safety
KoreanEasy cannot technically authenticate an SMS sender. The university portal link is a shortcut to the official Joongbu SSO domain. Open it independently; never provide passwords or OTP codes to KoreanEasy or through suspicious SMS links.

## Notes
No build step or npm dependencies are required. Vercel serves `index.html` and deploys the serverless function at `/api/explain`.
