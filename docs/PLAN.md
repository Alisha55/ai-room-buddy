# AI Room Buddy: Build Plan (V1)

**Rules for Codex**
- Work on ONE task at a time, in order. Do not build ahead.
- Explain the plan before coding. Explain what was built and how to test it after.
- Tick the checkbox in this file when a task is done, then commit.
- Ask before adding any new dependency or service.
- API keys live only in `.env.local` and are used server-side only.
- Never store image bytes in job state. Pass image URLs or file paths.

## Current status
Currently working on: Milestone 0, Task 0.1

## Architecture in one view

```
Upload + config (region, style, mode, dimensions, constraints)
        |
STEP 1: Image Analyser (vision model)
   input : original photo + region + style + mode + optional dimensions
   output: validated JSON -> anchors, fixed electrical, ceiling fans/lights,
           retained_existing_items, visual_rulers (clearances), redesign_prompt
        |
STEP 2: Image Renderer (image-to-image model)
   input : original photo + redesign_prompt ONLY (does not re-analyse the room)
   output: redesigned image
        |
Anchor check (compare original vs render, retry once if drift)
        |
STEP 3: Item extraction (original vs redesign, delta-only, bounding boxes)
        |
Crop each item -> visual search (parallel) -> fallback text search
        -> stock filter -> judge (top 1 + 2 backups) -> priority buckets + total
        |
Results view: before/after slider, hotspot pins, product cards
```

---

## Milestone 0: Project foundation
Goal: an empty app that runs on my computer.
- [ ] 0.1 Create Next.js + TypeScript + Tailwind app in this folder
- [ ] 0.2 Add `.env.example` (GEMINI_API_KEY, SERPAPI_KEY) and confirm `.gitignore` blocks `.env.local`
- [ ] 0.3 Home page shows "AI Room Buddy"
- [ ] 0.4 Commit and push to GitHub

**Done when:** `npm run dev` runs and I can see the home page in my browser.

## Milestone 1: Risk spikes (scripts only, no UI)
Goal: find out whether the AI pieces work before building the app around them.
Test photos: 10 to 15 real UAE/India room photos in `/spike/photos` (add this folder to `.gitignore`).

**Step 1 and Step 2 handoff**
- [ ] 1.1 Script: Step 1 analyser. Send a photo to Gemini and get back the JSON (anchors, fixed electrical, fans/lights, retained items, visual rulers) plus a `redesign_prompt`. Print and save it
- [ ] 1.2 Script: Step 2 renderer. Send the original photo + `redesign_prompt` to the Gemini image model and save the result
- [ ] 1.3 Run 1.1 and 1.2 on all test photos. I check by eye: did windows, doors, balcony sliders and AC units stay in place? Did furniture look sensibly sized?
- [ ] 1.4 Try 2 or 3 image models or prompt variants if anchors drift. Record which works best

**Item extraction and crops**
- [ ] 1.5 Script: compare original vs redesign and list newly added items with bounding boxes (delta-only rule, Prompt B)
- [ ] 1.6 Crop each item and save it. I check: are the crops clean and recognisable?

**Local product search**
- [ ] 1.7 Script: send one crop to SerpApi (Google Lens, `gl=ae`) and print results
- [ ] 1.8 Script: text-search fallback on Google Shopping (`gl=ae` and `gl=in`)
- [ ] 1.9 I check: are results buyable, local (UAE/India), priced in AED/INR, and in stock?
- [ ] 1.10 Write findings in `docs/SPIKE_NOTES.md` (what worked, what failed, what to change, rough cost and time per run)

**Done when:** I know whether image fidelity, crops and local search are good enough to proceed.

**DECISION GATE:** if anchors drift badly, crops are unusable, or local search returns junk, stop and rethink before Milestone 2.

## Milestone 2: App skeleton (no real AI)
Goal: the full user flow works with fake data.
- [ ] 2.1 Upload page with photo preview
- [ ] 2.2 Region toggle (UAE/AED, India/INR)
- [ ] 2.3 Style preset dropdown (Warm Minimalist, Japandi, Modern Organic, Contemporary)
- [ ] 2.4 Mode selector (Tenant Refresh, Empty Apartment Move-In). Listing Agent comes later
- [ ] 2.5 Optional dimensions inputs: length, breadth, ceiling height (cm)
- [ ] 2.6 Submit leads to a results page with fake progress steps ("1. Locking windows & walls...", "2. Measuring corner clearances...", "3. Designing makeover...", "4. Sourcing local furniture...")
- [ ] 2.7 Fake results page with placeholder before/after images and fake product cards

**Done when:** I can go from upload to a fake results page on both my phone browser and laptop.

## Milestone 3: Real two-step redesign (first demo)
Goal: photo in, real makeover out.
- [ ] 3.1 Server route that receives the photo and keeps API keys server-side
- [ ] 3.2 Temporary image storage with auto-delete (ask me which service before adding it)
- [ ] 3.3 **Step 1 (Image Analyser).** Input: original photo + region + style + mode + optional dimensions. Output: one validated JSON object containing:
  - anchors (doors, windows, balcony sliders, built-in cupboards) with positions
  - fixed_electrical (split AC units, switchboards, thermostats) with positions
  - ceiling_fans_lights (locked or upgradable, based on tenant mode)
  - retained_existing_items
  - visual_rulers: free-floor zones, 90cm door and cupboard clearance, walkways, corner clearances
  - redesign_prompt: one text prompt for the image model naming every locked anchor, every clearance zone, the style, and the items to add

  Use Prompt A from `docs/PROMPTS.md`. Validate the schema and retry once if malformed.
- [ ] 3.4 **Step 2 (Image Renderer).** Input: original photo + `redesign_prompt` only. Output: redesigned image saved to temporary storage. Step 2 must not re-analyse the room
- [ ] 3.5 Save the Step 1 JSON and `redesign_prompt` with each run so bad renders can be debugged by reading the prompt
- [ ] 3.6 Anchor check: a vision call comparing original and render for moved windows, doors or AC units. Retry Step 2 once if drift is found
- [ ] 3.7 Before/After slider on the results page
- [ ] 3.8 Real progress steps tied to the actual pipeline
- [ ] 3.9 Invalid image rejection (not a room, blurry, too dark) with a clear re-upload message

**Done when:** I upload a real room photo and get a believable redesign with anchors unmoved. Show it to a friend.

## Milestone 4: Differentiators (constraints)
Goal: the controls visibly change the output.
- [ ] 4.1 Tenant Mode toggle (no drilling or painting; ceiling fans and lights unchanged; plug-in or freestanding lamps only). Feeds Step 1 and the `redesign_prompt`
- [ ] 4.2 Keep Existing Furniture selector, tied to `retained_existing_items`
- [ ] 4.3 Empty Apartment Move-In mode logic (furnish a bare room fully)
- [ ] 4.4 Paste-a-lease-clause box, parsed into simple rules that feed the prompts
- [ ] 4.5 Inspiration photo upload (extract the style into the prompt)
- [ ] 4.6 Dimensions used to limit furniture size and enforce clearances

**Done when:** I can run the same photo with each toggle on and off and see a clear difference.

## Milestone 5: Shoppable items and local products
Goal: every newly added item has a real local product.
- [ ] 5.1 Step 3: extract 5 to 7 newly added items with bounding boxes, `is_newly_added: true`, and `regional_retail_query`. Use Prompt B (delta-only)
- [ ] 5.2 Crop each item on the server (padding, minimum size check)
- [ ] 5.3 Visual search per crop with SerpApi, run in parallel
- [ ] 5.4 Fallback: if no valid results, text search on Google Shopping (`gl=ae` or `gl=in`)
- [ ] 5.5 Stock filter (Rule C): discard "out of stock", "sold out", "currently unavailable", "notify me"
- [ ] 5.6 Judge step: a multimodal call picks the top 1 product + 2 backups per item
- [ ] 5.7 Normalise price, currency (AED/INR) and links

**Done when:** at least 4 of 5 items on a test room return a valid, in-stock local product.

## Milestone 6: Interactive shopping view
Goal: the final step of the PRD user journey.
- [ ] 6.1 Clickable hotspot pins on the redesigned image
- [ ] 6.2 Product cards (image, name, price, retailer, link)
- [ ] 6.3 Priority buckets: Day 1 Essentials, Functional Layer, Finishing Touches
- [ ] 6.4 Live Estimated Room Total
- [ ] 6.5 Swap to a backup product and update the total
- [ ] 6.6 Mobile polish

**Done when:** a friend can use it on their phone without my help.

## Milestone 7: Hardening and beta
Goal: safe and stable enough for real users.
- [ ] 7.1 Per-run cost and latency logging per step
- [ ] 7.2 Rate limiting and a per-run cost cap (there are no accounts, so abuse is a risk)
- [ ] 7.3 Auto-delete photos and lease text (for example after 24 hours) and a short privacy note on the upload page
- [ ] 7.4 Friendly error messages if any AI step or search fails
- [ ] 7.5 Deploy to Vercel (ask me before adding hosting)
- [ ] 7.6 Closed beta with 5 to 10 real tenants. Collect feedback in `docs/FEEDBACK.md`

---

## Later (do NOT build yet)
- Listing Agent Mode and shareable buyer view (needs saved results)
- Lease PDF upload and parsing
- Own product catalog with embeddings
- Accounts, saved projects, multi-turn editing, budget controls

## Open questions from the PRD
- Shareable buyer view needs saved results, which conflicts with "no saved projects". Decide before building Listing Agent Mode
- Retailer links are shown but there is no checkout. Confirm wording
- Clearances from a photo are estimates, so label them "approximate" in the UI
- Target pipeline time is 15 to 25 seconds. Search must run in parallel

## Decisions log
(Add short notes here as decisions are made, for example "Chose Supabase Storage for temporary images".)
