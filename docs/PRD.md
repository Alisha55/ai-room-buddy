AI Room Buddy (V1.1)
Problem Statement: 
Homeowners, tenants, and real estate agents in the UAE and India struggle to transform empty or dated rooms into cohesive, functional spaces:
Unrealistic AI Renders: Existing tools ignore real room dimensions and corner clearances, resulting in overstuffed layouts or moved architectural elements (windows, balcony doors, AC vents).
Unbuyable & US-Centric Catalogs: Horizontal AI tools display items priced in USD from US retailers with no local availability, delivery context, or actual SKU dimensions.
Tenancy & Existing-Furniture Friction: Tenants face strict deposit rules (no drilling, painting, or structural changes) and often must design around bulky landlord-provided furniture or furnish bare apartments on a phased move-in budget.
Goal
AI Room Buddy is an interior design and shopping planner that turns a room photo into a photorealistic makeover paired with locally purchasable products (AED/INR) keeping in mind the room dimensions and constraints.
Core Differentiators:
Spatial & Dimension Guardrails: Uses visual rulers and user-entered dimensions to enforce walkable clearances and prevent corner overstuffing.
Renter & Landlord Compliance: Supports a one-click Tenant Mode (deposit-safe swaps), and Keep-Existing-Furniture locks.
Empty-Room Move-In Priority Planner: Organizes recommended local products into phased purchase buckets (Day 1 Essentials, Functional Layer, Finishing Touches).
Regionally Grounded Visual Shopping: Crops detected furniture items using bounding boxes to match real products from UAE and India retailers with local prices and links.

Target segments

Segment
Primary Goal
Key MVP Workflow
Tenants & Homeowners (B2C)
Refresh a lived-in room without breaking lease rules, or furnish an empty apartment along with a shopping list of products locally.
Upload room photo  set style or upload inspirational photo, dimensions, region (UAE/India), & Tenant/Empty-Room constraints  get makeover + prioritized local shopping list.
Real Estate Agents & Portals (B2B Angle)
Help prospective buyers/tenants visualize bare off-plan units or outdated listings (e.g., Bayut / Property Finder context).
Upload bare listing photo  select Listing Agent Mode  generate staged room + total turnkey furnishing cost summary + shareable buyer view.




MVP Scope for V1.0
Single room image upload + Region toggle (UAE — AED / India — INR).

Constraint & Preference Controls:
Style Input: Style preset dropdown (Warm Minimalist, Japandi, Modern Organic, Contemporary) OR optional Inspiration Photo upload.
User Mode: Tenant Refresh, Empty Apartment Move-In, or Listing Agent Staging.
Dimensions (Optional Override): Length, breadth and ceiling height (cm) inputs to calibrate spatial limits.
Renter & Furniture Guardrails: Tenant Mode (No Drilling/Painting) toggle, and Keep Existing Furniture selector.

Spatial Analysis & Editorial Room Redesign: Multimodal AI extracts architectural anchors and visual-ruler clearances, then generates a photorealistic redesigned room image.

Shoppable Item Extraction & Local Matching: Extracts 5–7 items or items added by AI with bounding boxes, crops items on the backend, searches local retail inventory, re-ranks for visual similarity, and return the product links in a priority order (starting from absolute necessary things to least cosmetic stuff) with a live Estimated Room Total. 

Out of scope
User authentication, saved accounts, or multi-turn chat editing.
Direct retailer inventory API webhooks for visualization of the room from that particular vendor inventory.
Room makeover with budget controls

User Journey
Upload & Configure - User uploads Room Photo + selects Region (UAE/India),Style or Upload inspiration, Mode, Dimensions & Constraints, Renter and furniture guardrail. 

Spatial & Constraint Extraction (AI Step 1) - Vision model locks windows/doors/AC vents, calculates clearances via visual rulers, parses inspo inputs, and builds the Editorial Image Prompt.

 Photorealistic Redesign (AI Step 2) - Image-to-Image model renders the redesigned room respecting anchors & clearances.

Item Detection & Bounding-Box Visual Search (AI Step 3) - Vision model outputs items added by AI + bounding boxes → Backend crops each item → Visual Search API fetches local UAE/India products → Multimodal Judge picks Top 1 + 2 backups.

Interactive Makeover & Priority Shopping View -clicks hotspot pins on the image, and browses Priority Buckets (Day 1 / Functional / Finishing) with Total Cost & Retailer Links 

Fallbacks and Edge cases Handling
Invalid Image Rejection: Reject uploads that are not indoor rooms (e.g., selfies, outdoor landscapes, blurry/pitch-black photos) with a clear user prompt to re-upload.

Search Fallback Rule: If cropped visual search returns zero valid retail URLs for a small decor item, automatically fall back to a regional Google Shopping text search (search_query + gl=ae/in).

Progressive Latency UX: Display real-time step indicators ("1. Locking windows & walls... 2. Measuring corner clearances... 3. Designing makeover... 4. Sourcing local UAE/India furniture...") during the pipeline execution. The search should be made parellel

Guardrails
Ready-to-Use Prompt Additions for Your Pipeline
A. Add to Step 1 (analyze_space Prompt)
Plaintext
### Strict Structural, Utility & Mode Guardrails
1. Architectural Anchors: Lock all doors, windows, balcony sliders, and built-in cupboards in their exact positions. Enforce a 90cm unobstructed opening clearance in front of every door and built-in cupboard.
2. Fixed Electrical & Appliances: Identify all wall-mounted split AC units, switchboards, stabilizers, and thermostats. Lock their positions and forbid placing tall furniture, headboards, or wall decor over them.
3. Ceiling Fans & Lighting Rule:
   - IF tenant_mode == true: Keep all existing ceiling fans and light fixtures 100% unchanged in both position and appearance. Only add plug-in or freestanding lamps.
   - IF tenant_mode == false: Keep all ceiling fans and lighting fixtures at their exact existing wiring coordinates, but you may upgrade the fixture design/style (respecting ceiling fan blade clearance).
4. Existing Furniture Inventory: List all major existing furniture visible in the original photo (e.g., bed, sofa, dining table) under `retained_existing_items` so they are preserved unless the user requested replacement.
B. Add to Step 3 (extract_items Prompt — Comparing Original vs. Redesigned Image)
Plaintext
### Delta-Only Shopping Extraction Rule
You are given BOTH the Original Room Photo and the Redesigned Room Image.
- Compare both images carefully. Extract ONLY newly added or replaced movable items (e.g., new rug, accent chair, nightstand, plug-in lamp, curtains, wall art, cushions).
- DO NOT include architectural elements, built-in cupboards, retained existing furniture from the original photo (such as an existing bed or sofa that was kept), or unchanged ceiling fans/lights.
- For every extracted item, output `"is_newly_added": true` and verify `"regional_retail_query"` targets local retailers in the user's region (UAE or India).
C. Add to Backend Product Filter Logic (PRD Spec)
Stock Check Filter: In your product search parser, inspect the merchant snippet/availability metadata and discard any candidate containing "out of stock", "sold out", "currently unavailable", or "notify me" before sending candidates to the multimodal visual re-ranker.






