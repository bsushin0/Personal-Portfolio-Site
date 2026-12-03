# Progress Tracker

All active goals and work logs are recorded here by Mira and her team.

---

<!-- Agents append entries below in this format:

## [YYYY-MM-DD] [agent-name]
- Task: [what was done]
- Files modified: [list]
- Files created: [list]
- Status: COMPLETE | BLOCKED | IN PROGRESS
- Next: [next agent, or NONE]

-->

## [2026-12-03] v4.5.0 Relay and Emzi as full apps, with idea and mobile plan links
- Task: Relay and Emzi are now full desktop apps. Their first versions moved to /idea on each app, and each has a /mobile page with the Android and iPhone design proposal
- Projects: lib/projects.ts gets an optional links list (label, address, icon). Relay and Emzi list "The idea" and "Mobile plan", and their descriptions now describe the full apps
- Where the links show: the boarding pass on the home page (new info and phone icons in flight-deck.js), the project cards on /quick, and the Links section of each case study
- Case studies: Relay's result and Emzi's approach describe the full apps; demo buttons read "Open Relay" and "Open Emzi"
- Files: lib/projects.ts, lib/case-studies.ts, app/(lite)/work/[slug]/page.tsx, app/(lite)/quick/page.tsx, public/flight-deck.js, package.json 4.5.0
- Status: IN PROGRESS (built from site-fixes-v4.4, so it merges after that PR; needs a signed commit for the Vercel preview)
- Next: NONE

## [2026-11-25] v4.4.0 server-rendered content, case studies, link previews, quick view
- Task: Fixes from the Nov 25 site audit. The logbook and projects only appeared after JavaScript ran, the hero h1 read "SushinBandha", link previews had no image, robots.txt still had the template sitemap line, and the sitemap listed one URL
- Server render: app/(deck)/page.tsx edits deck-markup.html on the server (exact anchors, build fails if one goes missing): h1 gets a space, logbook rows are written into #lbRows (flight-deck.js still replaces them), Featured Projects gets a line of case study links, hero gets a Quick view button. deck-markup.html, deck.css and flight-deck.js are unchanged
- Case studies: lib/case-studies.ts holds problem, approach, result, what broke and demo link for all 9 projects; pages at /work and /work/[slug]. Fields left null show a dashed "to fill in" box on preview builds and are hidden on production (VERCEL_ENV)
- Previews and SEO: /og.png drawn at build time with next/og, summary_large_image card, canonical URL per page, schema.org Person JSON-LD on / and /quick, sitemap lists every page, robots.txt points at it
- Quick view: /quick, a one-screen summary with resume, LinkedIn, GitHub, current roles and project links. New (lite) route group with its own small CSS: no Tailwind, web fonts or chatbot
- Files: app/(deck)/page.tsx, app/(lite)/*, app/og.png/route.tsx, app/sitemap.ts, app/(site)/projects/preflight-briefer/page.tsx, lib/{case-studies,site-metadata,projects}.ts, public/robots.txt, public/project-banners/emzi.svg, package.json 4.4.0
- Dec 3: Relay and Emzi MVPs built in their own repos (bsushin0/Project-Relay, bsushin0/Project-Emzi). Relay now links its code and is no longer marked private; Emzi added as project 9 with a banner and case study. Both are deployed as their own Vercel projects at relay.sushinbandha.com and emzi.sushinbandha.com, marked "available" with demo links on their case studies
- Not verified: no local build (dependencies not installed here) and the Vercel preview is blocked until the branch head is a signed commit
- Status: IN PROGRESS (awaiting a signed commit for the preview, then owner review; placeholders to fill)
- Next: NONE

## [2026-10-28] claude — v4.3.0 nearest live feeds, transcripts, quieter effects
- Task: Owner asked for live transcripts in the radio feed while LiveATC audio plays, a LIVE ATC on/off button in the cockpit header, feeds chosen from the visitor's location, and less sound-effect noise (departure board especially)
- Feeds: lib/atc-feeds.ts, 45 airports / ~115 LiveATC mounts curated by hand from LiveATC airport pages (their ToS bars automated scraping; keep it hand-maintained). /api/wx now also returns coarse lat/lon (0.1°) from Vercel IP geolocation; the radio tunes the nearest airport within 250 mi (else KLAF) and has an airport picker. Mounts fall back in order when one is down
- Transcripts: browser detects each transmission on the live feed, downsamples to 8 kHz mono WAV and posts it to the new app/api/atc-transcribe route (Gemini via GOOGLE_GENERATIVE_AI_API_KEY; ATC_TRANSCRIBE_MODEL / ATC_TRANSCRIBE_LIMIT optional, default 150 clips per IP per hour). Lines show in the feed and on the floating LIVE ATC bar; nothing stored
- Header: LIVE ATC button (amber connecting, red live) next to Sound; Live ATC in the mobile flight-plan menu; L toggles anywhere
- Sound: master effects volume 0.55, departure board plays one soft flap burst instead of a tick per character, no sound on row hover, softer waypoint/callout chimes, quieter key ticks
- Files: public/flight-deck.js, app/(deck)/{deck-markup.html,deck.css,page.tsx}, lib/atc-feeds.ts, app/api/atc-transcribe/route.ts, app/api/wx/route.ts, package.json 4.3.0
- Status: COMPLETE (awaiting owner review on the Vercel preview)
- Next: NONE

## [2026-10-28] claude — v4.2.0 live ATC, takeoff roll, medical calls
- Task: Owner asked for live LiveATC audio with channel switching, a takeoff-roll scroll where the runway passes underneath and each waypoint's panels arrive at its flight level, a more embedded EMT experience with random life-saving events, and a check of Resend and other connections
- Radio: real KLAF frequencies (TWR 119.600, GND 121.900, Grissom APP 123.850, ATIS 127.750 simulated, Guard 121.500 simulated). LISTEN LIVE streams LiveATC mounts klaf / klaf1_gnd2 (fallback klaf1_gnd) / klaf1_app straight from d.liveatc.net in the browser through MediaSource (starts in a few seconds; a bare <audio> took 20+ s on the 8 kbps feeds), radio band-pass, real level meter driving the RX light, floating LIVE ATC pill with channel switch when the radio is off-screen, stops when the tab is hidden, LiveATC.net credit links. Not proxied (ToS 3.3). ToS 3.15 asks to consult LiveATC before linking directly to streams; window.FD_LIVEATC = false disables it
- Hero: pinned takeoff roll (stage sticky over +160vh): runway drawn in true perspective streams toward and under the viewer, callouts AIRSPEED ALIVE / ROTATE / POSITIVE RATE, pitch-up drops the horizon, level-off back to cruise before CREWS
- Waypoints: panels fly in from the left/right/front when the section reaches its flight level, with a LEVEL OFF readout
- EMT: the 7 boxed monitors became thin live ECG traces; one docked patient monitor (bottom left, compact until hover/focus); random medical calls (cardiac arrest with CPR rate meter and AED shock, tourniquet, choking, anaphylaxis, stroke BE FAST, hypoglycemia), timed and scored, max 4 random per session, AUTO toggle, RUN A CALL on demand
- Contact API: confirmation email contained raw code text ("...(resumeBuffer && {...})") in its HTML and no sign-off — fixed; subject is optional (the form allowed blank but the API rejected it with "Missing required fields"); visitor input HTML-escaped in both emails; notification email sets reply-to; real LinkedIn/GitHub links
- Files: public/flight-deck.js, app/(deck)/deck-markup.html, app/(deck)/deck.css, app/api/contact/route.ts, package.json 4.2.0
- Verified: harness at 1440x900 and 390x844 (no horizontal overflow, no page errors), live audio through LiveATC in headless Chromium for TWR and GND with channel switching, all six medical calls end to end
- Status: COMPLETE (awaiting owner review on the Vercel preview)
- Next: NONE

## [2026-10-09] claude — v4.1.0 Flight Deck from the approved mock
- Task: Rebuild the home page from the approved v4 walk-through mock (owner: "this is not what we had in the last iteration"), remove the airplane, keep a centered runway, and make the climb drive background effects all the way to the bottom
- Source: mock recovered by replaying session 4a541f6b (artifact links had expired); patched for resume-synced content, no aircraft, projected world background, live endpoints
- Files created: app/(deck)/{layout.tsx,page.tsx,deck-markup.html,deck.css}, public/flight-deck.js, lib/{profile,site-metadata}.ts
- Files moved: app/layout.tsx → app/(site)/layout.tsx, app/projects → app/(site)/projects
- Files deleted: app/page.tsx, app/flight.css, components/flight/*, context/flight-context.tsx, lib/flight.ts; dependency three + @types/three
- Verified: next lint 0 errors, next build OK; production server — deck renders with live /api/wx, 9 logbook rows, 8 departures, 25 credentials, cert PDFs, briefer page unaffected; artifact checked at 1440px and 390px (no overflow), day/night/overcast
- Status: COMPLETE (awaiting owner review)
- Next: NONE

## [2026-10-09] claude — v4.0.1 resume sync
- Task: Sync site content to the updated Detailed/Brief resumes (resume is source of truth)
- Changes: 60,000+ patrons; clinical rotations Fall 2026; licensed EMT (NREMT, NJ, IN); +Google AI Professional Certificate, NJ/IN EMT licenses, Golf Cart Safety (25 credentials); PSEG 2024 Automation & Internal Tools bullets; PSSP bullets; BASF model Scikit-learn (not TensorFlow/Keras); project titles/tags; degree wording (B.S. AI); +HCI, Database Systems coursework; languages; headline; confirmation-email bio
- Files: lib/{experience,projects,skills,education,certifications,flight,embeddings}.*, components/flight/{crew-briefing,ground-school,hero,flight-footer,logbook,patches}.tsx, app/layout.tsx, app/api/contact/route.ts, public/sushin-bandha-resume.pdf (Detailed resume), package.json 4.0.1
- Private (git-ignored): resumes copied to private/documents/; bio/*.md rewritten to resume facts (backup in private/documents/bio.bak-2026-10-09); embeddings regenerated
- Status: COMPLETE (awaiting owner review)
- Next: NONE

## [2026-10-09] claude — v4.0.0 "Flight Deck"
- Task: Build the approved v4 aviation/EMT/AI redesign into the Next.js app
- Files created: app/flight.css, app/api/wx/route.ts, context/flight-context.tsx, lib/{flight,experience,education,skills}.ts, components/flight/* (flight-header, sky, hero, plane-3d, primitives, crew-briefing, logbook, departures, ground-school, radar, patches, radio-contact, flight-footer, plane-cursor)
- Files modified: app/layout.tsx, app/page.tsx, app/globals.css, components/chatbot.tsx (First Officer label), lib/mongo-analytics.ts + app/api/events/route.ts (squawk event), next.config.mjs (X-Frame-Options SAMEORIGIN), package.json (three, 4.0.0), README.md
- Files deleted: legacy section components (hero, about, interests, experience, projects, education, skills, certifications, contact-form, footer, navbar), ambient-background, floating-orbs, cursor-system, tilt-card, mode-toggle, lib/motion-variants.ts
- Verified: tsc clean, eslint 0 errors, next build OK; production server checked at 1440px and 390px (no horizontal overflow, no page errors), WebGL plane + no-WebGL fallback, squawk 7700, logbook/boarding-pass/radar/cert dialogs, mobile flight-plan menu
- Not done: sound pack, LiveATC audio (licensing open); chatbot embeddings (lib/embeddings.json) still mention AP credits from the private bio (regenerate with pnpm build:embeddings)
- Status: COMPLETE (awaiting owner review)
- Next: NONE

## [2026-06-08] mira — v3.12.20
- Task: Integrate MongoDB Atlas, Neon documentation, and Braintrust LLM observability
- MongoDB (free M0 tier):
  - lib/mongodb.ts — singleton client with Next.js hot-reload safe pattern; graceful null fallback
  - lib/mongo-analytics.ts — server-side event helpers (logEvent, getEventCounts, getTopProjects, getTopBrieferAirports)
  - lib/analytics.ts — client-side trackEvent() helper (sessionStorage session ID, fire-and-forget)
  - app/api/events/route.ts — POST endpoint; validates type, sanitizes metadata, writes to MongoDB "events" collection
  - components/visit-tracker.tsx — added page_view event alongside existing Neon visit log
  - components/projects.tsx — project_click events on GitHub + Live Demo links
  - components/chatbot.tsx — chatbot_open event on corner button click
  - app/projects/preflight-briefer/client.tsx — briefer_use event on form submit
- MongoDB CMS:
  - lib/mongo-cms.ts — getCmsProjects, getCmsCertifications, upsertProject, upsertCertification (static fallback when collection empty)
  - app/api/cms/projects/route.ts — GET (MongoDB or static) + POST (upsert, x-cms-secret auth)
  - app/api/cms/certifications/route.ts — same pattern
  - app/api/cms/seed/route.ts — POST to seed DB from static TS data (idempotent upsert)
- Braintrust (free tier ~1000 logs/month):
  - lib/braintrust.ts — logLLMCall() wrapper; asyncFlush, fully non-blocking, no-op when key not set
  - app/api/brief/route.ts — logs Anthropic/Claude calls with tokens + latency
  - app/api/chat/route.ts — logs Gemini calls with context chunks + latency
- Neon: added comprehensive doc comment to lib/db.ts explaining tables, routes, and relationship to MongoDB layer
- .env.local: added MONGODB_URI, CMS_SECRET, BRAINTRUST_API_KEY placeholders with setup instructions
- package.json: added mongodb ^6.12.0 + braintrust ^0.0.185, bumped to 3.12.20
- Status: COMPLETE
- Next: Run `pnpm install`, fill MONGODB_URI + BRAINTRUST_API_KEY in .env.local, run `/api/cms/seed` once after Atlas cluster is connected

## [2026-06-08] mira — v3.12.20
- Task: Activate MongoDB Atlas + BrainTrust integrations (code was pre-built; wired up credentials)
- Changes:
  - .env.local — added MONGODB_URI (Atlas M0 free tier, portfolio db), BRAINTRUST_API_KEY, CMS_SECRET
  - scripts/seed-mongodb.ts (new) — standalone seed script to populate projects + certifications collections
- Integration status:
  - Neon PostgreSQL ✅ (visit_logs, contact_submissions — already live)
  - MongoDB Atlas ✅ (events analytics + CMS — activated; seed pending user run)
  - BrainTrust ✅ (LLM observability for /api/brief and /api/chat — activated)
- Files created: scripts/seed-mongodb.ts
- Files modified: .env.local, package.json (3.12.19 → 3.12.20)
- Status: COMPLETE — user must run terminal steps below
- Next: pnpm install, seed MongoDB, push Vercel env vars, git push

## [2026-06-08] mira — v3.12.19
- Task: Add ANTHROPIC_API_KEY to .env.local to enable Pre-Flight AI Briefer API route
- Files modified: .env.local (appended ANTHROPIC_API_KEY)
- Status: COMPLETE
- Next: Run `pnpm install` (SDK upgrade 0.24→0.102), run cleanup `git rm -r --cached` for junk files, then push to Main-Dev

## [2026-06-08] mira — v3.12.18
- Task: Integrate Pre-Flight AI Briefer directly into portfolio as live demo page at /projects/preflight-briefer
- Files created: types/aviation.ts, lib/aviation-api.ts, lib/briefing-prompt.ts, app/api/brief/route.ts, components/briefer-wx-card.tsx, components/briefer-output.tsx, components/briefer-sigmet-strip.tsx, app/projects/preflight-briefer/page.tsx, app/projects/preflight-briefer/client.tsx
- Files modified: lib/utils.ts (added isValidICAO + formatTime), lib/projects.ts (liveUrl → /projects/preflight-briefer), package.json (added @anthropic-ai/sdk ^0.24.0, bumped to 3.12.18)
- Status: COMPLETE
- Next: Install @anthropic-ai/sdk (pnpm install), push to Main-Dev

## [2026-06-08] mira — v3.12.17
- Task: Content accuracy audit — fix clinical rotation dates/hours, update About clinical hours claim, add NREMT EMT to hero roles
- Changes:
  - experience.tsx — clinical rotation entries (id:7 IU Health ER, id:9 TEAS EMS): corrected period from Oct-Dec 2026 → Oct-Dec 2025; corrected hours from 28h → 12h in summary, description, and narrative
  - about.tsx — updated "56+ hours" → "24+ hours" of clinical field experience (2 rotations × 12h = 24h)
  - hero.tsx — added "NREMT EMT" to ROLES typewriter array
  - package.json — 3.12.16 → 3.12.17
- Files modified: components/experience.tsx, components/about.tsx, components/hero.tsx, package.json
- Status: COMPLETE
- Next: NONE

## [2026-04-28] mira — v3.12.12
- Task: Add facial activity and ambient animations to the avatar SVG across all three surfaces (hero static, scroll traveler, corner chat button)
- Architecture: Converted `AvatarFaceSVG` (hero.tsx) and `AvatarFace` (chatbot.tsx) from plain SVG returns to animated React components. Both accept a `mode` prop (full/traveler/static) that controls which animation layers run. All animations are CSS transform + React state — no SVG filters, no per-frame setState.
- Animations implemented:
  - Blink: random every 3–6s, 20% double-blink, 120ms close + open via `scaleY(0.08)` on eye ellipse `<g>` with `transform-box: fill-box`
  - Gaze drift: pupils translate ±2.5px X, ±2px Y every 4–8s, return over 1.2–2s (0.8s CSS transition)
  - Hover: `scaleY(1.15)` on eye ellipses + pupil `-0.5px` Y shift
  - Click: `scaleY(0.25)` happy squint + wider mouth path (`Q 30 45`) for 400ms
  - Eyebrow raise: pupil `-1.2px` Y shift every 10–18s for 1.5–2s
  - Mouth widen: path shifts to `Q 30 44.5` every 8–15s for 2–3s
  - Ambient glow pulse: CSS `@keyframes avatar-face-glow-pulse` (scale 1.0→1.028, 3.2s) on face `<circle>` via `.avatar-face-glow-pulse` class
- Surface routing: hero static = full, scroll traveler = traveler (blink only), corner button = full, chat header avatar = full, message-row icon avatars = static
- Files modified: components/hero.tsx, components/chatbot.tsx, app/globals.css, package.json
- Files created: none
- Status: COMPLETE
- Next: NONE

## [2026-09-27] mira — v3.13.0
- Task: Sync site content with the Sep 2026 resumes (Brief + Detailed) and run the pre-production final check
- Content changes:
  - lib/projects.ts — added Relay, AeroLog, TraineeFlightOps (TFO), LostLink; AiRa entry now describes its move from RAG bot to agentic model (its earlier working name, "Custom Agentic AI Chatbot", is intentionally NOT a separate project)
  - components/experience.tsx — clinical rotations 12 hrs -> 28 hrs each (matches 56+ total already on the NREMT card and in the chatbot knowledge)
  - components/about.tsx — 24+ -> 56+ clinical hours; added a short paragraph on TFO and Relay
  - components/skills.tsx — added Figma
  - lib/certifications.ts, lib/embeddings.json — removed NREMT EMS ID from public text and chatbot knowledge; chatbot clinical dates aligned to Oct-Dec 2025
- Fix: app/api/brief/route.ts — Response.json -> NextResponse.json (main-branch build was failing type-check on Main-Dev)
- Files created: public/project-banners/{relay,aerolog,tfo,lostlink}.svg
- Status: COMPLETE (pending PR preview review)
- Next: regenerate lib/embeddings.json from the private bio files so the chatbot knows the new projects

## [2026-04-28] mira — v3.12.8
- Task: Unify hero avatar and scroll-driven shrinking animation into one seamless continuous object
- Architecture: Replaced discrete Framer Motion layoutId hero→corner morph with a scroll-driven fixed overlay "ScrollTraveler". The traveler is anchored at the corner button DOM position, but at scroll=0 applies a translateX/Y + scale transform to visually sit exactly over the hero avatar. As scrollYProgress advances to 0.85, both transform components interpolate to identity, landing the traveler precisely at the corner. The corner button then fades in (traveler fades out), completing the handoff.
- Key changes:
  - components/hero.tsx — removed old simplified-SVG flying clone; removed layoutId from hero avatar wrapper; added scroll traveler (fixed motion.div using useMotionValue + useMotionValueEvent, driven by scrollYProgress); added offsetXRef/offsetYRef/scaleRatioRef measured from avatarWrapperRef.getBoundingClientRect() on mount/resize; ease-in-out quad easing on all three interpolated values; traveler renders AvatarFace SVG (consistent with corner button), fades in at scroll 0.01→0.12, holds, fades out 0.72→0.85; removed useTransform flyingScale/flyingOpacity; kept heroAvatarOpacity fade (0→0.35)
  - components/chatbot.tsx — AvatarCornerButton returns null when !isPastHero (traveler owns that visual); removed ghost ring placeholder (State 1); corner button mounts with opacity/scale fade-in (not spring from hero) since traveler has already delivered the visual; retained layoutId="aira-avatar" for corner-button → chat-panel-header morph
  - package.json — 3.12.7 → 3.12.8
- Files modified: components/hero.tsx, components/chatbot.tsx, package.json
- Files created: none
- Status: COMPLETE
- Next: NONE

## [2026-04-27] mira — v3.12.2
- Task: Hero → button scroll transition with shared layout animation (AiRa avatar morphs from hero to corner button on scroll)
- Files modified:
  - context/chat-context.tsx — added isPastHero + setIsPastHero to ChatContextValue and ChatProvider state
  - components/hero.tsx — added layoutId="aira-avatar" motion.div wrapping AiAvatar; intro speech bubble (INTRO_MESSAGE, fires once per session after 1.5s, auto-dismisses after 5s, hasShownIntroRef gate); avatar visibility toggled via isPastHero from context; AnimatePresence + X close button on tooltip; imported useChatContext, AnimatePresence, X, useState
  - components/chatbot.tsx — AvatarCornerButton reads isPastHero/setIsPastHero from context (removed local state); IntersectionObserver threshold lowered 0.15→0.05; always mounted (removed AnimatePresence gate); State 1 renders placeholder outlined ring with 12% ghost silhouette; State 2/3 renders layoutId="aira-avatar" motion.button with spring stiffness:280 damping:22; tooltip only shown when isPastHero; removed outer AnimatePresence wrapper in Chatbot export
  - app/layout.tsx — added LayoutGroup id="aira-shared" wrapping {children} + Chatbot so all three layoutId instances share the same group
  - package.json — 3.12.1 → 3.12.2
- Status: COMPLETE
- Next: NONE

## [2026-04-27] mira — v3.12.1
- Task: Four focused fixes — tooltip randomization, animation lag, avatar alignment, coursework modals
- Files modified:
  - components/chatbot.tsx — replaced single-message SECTION_TIPS with per-section message pools (3–4 messages each); pickTooltip() selects randomly with no-consecutive-repeat via lastUsedIndex ref; isAnimatingRef gate debounces rapid IntersectionObserver crossings (600ms lockout); tooltip simplified to single CTA string (no quip/cta split); avatar container refactored to position:relative w-16 h-16 fixed container with pulse ring at inset:-4px and avatar button at inset:0 (concentric circles fix); added will-change:transform,opacity to outer motion.div, tooltip, and pulse ring; AnimatePresence mode="wait" on tooltip to prevent double-fire re-renders
  - components/education.tsx — added courseDetails record with first-person factual narratives for all 12 Purdue courses + 10 Anthropic Academy courses; CourseBadge component with cursor-pointer + hover highlight + keyboard support; CourseModal using Radix Dialog (same pattern as skills.tsx); section subtitle updated to hint at click affordance
  - package.json — 3.12.0 → 3.12.1
- Status: COMPLETE
- Next: NONE

## [2026-04-27] mira — v3.12.0
- Task: Avatar UX overhaul — eliminate dual-avatar, unified single avatar system
- Files modified:
  - components/chatbot.tsx — added AvatarCornerButton with layoutId="aira-avatar" shared to chat header; IntersectionObserver hero detection; section-aware tooltips with CTA copy (4s auto-dismiss, X close, click-to-open-chat); prefers-reduced-motion respected; corner-avatar-float + corner-avatar-pulse CSS animations; no RAF setState on scroll/mouse
  - app/layout.tsx — removed AvatarGuide import and mount
  - app/globals.css — renamed guide keyframes to corner-avatar-float / corner-avatar-pulse
  - package.json (3.11.2 → 3.12.0)
- Files deleted:
  - components/avatar-guide.tsx
- Status: COMPLETE
- Next: NONE

## [2026-04-27] mira — v3.11.0
- Task: Three interactivity features — background personality animations, avatar guide bubble, avatar-to-chat morph
- Files modified:
  - components/ambient-background.tsx — personality animation system (shooting star, orb pulse, constellation, ripple, color shift) on 8–20s random timer; all effects respect prefers-reduced-motion
  - components/chatbot.tsx — rewired to ChatContext; Framer Motion layoutId avatar morphs between trigger button and chat header; AvatarFace SVG replaces Sparkles icon in all avatar positions (trigger, header, message rows)
  - app/layout.tsx — added ChatProvider wrapper, mounted AvatarGuide
  - app/globals.css — added avatar-guide-float and guide-pulse-ring keyframes
  - package.json (3.10.1 → 3.11.0)
- Files created:
  - context/chat-context.tsx — shared ChatProvider + useChatContext hook (isOpen, openChat, closeChat, toggleChat)
  - components/avatar-guide.tsx — floating avatar bubble that appears after hero scroll-past; IntersectionObserver per section fires contextual tooltips (3s auto-dismiss); click scrolls to top; chat sub-button opens chat
- Status: COMPLETE
- Next: NONE

## [2026-04-27] mira
- Task: v3.9.0 — five-feature release: featured project reorder, site-wide cursor/tilt animations, skills popups, cert PDF viewer, experience card collapse+modal
- Files modified:
  - lib/projects.ts (AiRa → id:2 moves to featured slot, Wine Varietals → second)
  - lib/certifications.ts (added pdfPath field to type + all 20 entries)
  - components/certifications.tsx (TiltCard on all cards, CertPdfModal with iframe #toolbar=0)
  - components/skills.tsx (TiltCard on all category cards, SkillModal with narrative + appliedAt for every skill)
  - components/experience.tsx (collapsed summary cards + ExperienceModal with bullets + biopic narrative per role)
  - package.json (3.8.0 → 3.9.0)
- Files created:
  - components/ui/dialog.tsx (Radix Dialog wrapper)
  - public/certs/nremt.pdf
  - public/certs/ferpa.pdf
  - public/certs/hipaa.pdf
  - public/certs/glba.pdf
  - public/certs/data-classification.pdf
  - public/certs/protecting-ssn.pdf
  - public/certs/claude-101.pdf
  - public/certs/claude-code-101.pdf
  - public/certs/intro-claude-work.pdf
  - public/certs/claude-code-action.pdf
  - public/certs/ai-fluency-framework.pdf
  - public/certs/claude-api.pdf
  - public/certs/intro-mcp.pdf
  - public/certs/ai-fluency-educators.pdf
  - public/certs/ai-fluency-students.pdf
  - public/certs/claude-vertex-ai.pdf
  - public/certs/teaching-ai-fluency.pdf
  - public/certs/ai-fluency-nonprofits.pdf
  - public/certs/intro-agent-skills.pdf
  - public/certs/intro-subagents.pdf
- Status: COMPLETE
- Next: NONE
