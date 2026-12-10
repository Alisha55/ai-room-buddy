# AI Room Buddy: Agent Instructions

## Product
Read docs/PRD.md for what we're building. Region is UAE (AED) or India (INR).
All model prompts live in docs/PROMPTS.md. Do not rewrite them without asking. Follow the Responsible AI section

## Tech stack
- Next.js with TypeScript, Tailwind CSS
- Gemini API for vision, bounding boxes, image editing, and judging
- SerpApi for local product search
- Hosting later: Vercel. Storage later: Supabase.

## Rules
- Work on ONE milestone or task at a time from docs/PLAN.md. Do not build ahead.
- Before writing code, briefly explain your plan in plain English.
- After finishing, explain what you built and how I can run and test it. I am a beginner.
- Keep code simple and commented. Prefer boring, common solutions.
- Never hardcode API keys. Read them from environment variables (.env.local).
- API keys must only be used server-side.
- Never store image bytes in job state; pass image URLs/paths.
- Ask me before adding any new dependency or service.
- Commit-sized changes: keep each task small enough to review.

## Definition of done
The app runs locally, I can test the feature by hand, and no errors in the console.
