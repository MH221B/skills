# LLM UI Smells — catalog and checklist

The test for every element (the "motivated move"): does it orient the user,
communicate state, or reduce cognitive friction? If a design choice only exists
to announce that the creator knew how to make it, cut it.

Work through this catalog twice: when reviewing a design plan against the
brief, and again when critiquing the built page (it also serves as the audit
checklist when inspecting a live UI).

Why these appear: unconstrained generation converges on the statistical
average of template pages (purple gradients, rounded cards, Inter, 3-column
grids); RLHF rewards output that *looks* high-effort at a glance; and prompt
context bleeds into user-facing copy.

## Smell 1: Monospace "eyebrows" & tactical furniture

- **Smell:** A tiny, uppercase, tracking-spaced, monospace label stamped above
  every header or card: `01 — FUNCTION, NOT FORM // ACTIVE | 37 UNITS`,
  `// SYSTEM STATUS: OPTIMAL`.
- **Why:** Making a generic container look "technical" or "futuristic";
  decorative cargo-culting.
- **Fix:** Remove the eyebrow. If the header alone (`Project Settings`)
  communicates the section, `// 02 — CONFIGURATION MODULE` is noise. Monospace
  tags and numbers are only justified for genuine terminal output or serial
  numbers.

## Smell 2: Context leakage in copy & headers

- **Smell:** The UI explains its own backend, architecture, or prompt
  parameters to the end user:
  - "Built with Hugo. Written from Neovim."
  - "All files processed locally in your browser for privacy." (on an internal utility)
  - "One campus. One app." (leaking the executive client brief)
  - "Real services, no mocks." (in code or test descriptions)
  - "Your upload is in the queue." / "Not processed yet." (the server's state, not the person's)
  - [Save 3 contacts as known people] (a database field, `relation: known`, turned into a label)
- **Why:** The model cannot separate *instructions given to it* from *what the
  user needs to read*.
- **Fix:** Audit every string through the user's eyes. Does the person using
  this tool care about your build tool or architectural constraints? If not,
  delete it.

## Smell 3: Pulsing badges & fake telemetry

- **Smell:** Pulsing neon green or blue radar dots beside labels that have no
  reason to pulse: an `ACTIVE` badge on a profile that is *always* active
  while logged in, a `VERIFIED` pill next to an internal system logo,
  `LIVE` / `SYNCED` / `SYSTEM READY` on static pages.
- **Why:** Training data is packed with SaaS landing pages showcasing
  simulated dashboards.
- **Fix:** Badges are for **exceptional state changes** (`DISCONNECTED`,
  `ERROR`, `SYNCING (3 items left)`). If a state is normal and perpetual, do
  not display a badge. Never animate a badge unless it represents an in-flight
  background process.

## Smell 4: The generic purple / aurora monoculture

- **Smell:** An unprovoked `#6366f1` / `#8b5cf6` indigo/violet primary button,
  135° diagonal gradients, and giant blurry gradient "aurora" blobs in the
  background.
- **Why:** The single most over-represented color scheme in modern template
  libraries.
- **Fix:** Ground the palette: high-contrast neutrals with a single,
  deliberate, brand-specific accent. Never use a gradient where a flat,
  confident solid works better.

## Smell 5: "Fingernail" cards & card inception

- **Smell:** Cards with a curved notch or colored pill tab sticking out of the
  top edge ("fingernails"), or cards nested inside cards inside cards in a
  `repeat(auto-fit, minmax(280px, 1fr))` grid.
- **Why:** LLMs struggle with whitespace and visual hierarchy; rather than
  typographic scale or margins, they wrap everything in a bordered container
  (`border border-slate-200 rounded-xl p-4 shadow-sm`).
- **Fix:** Separate content with spacing, divider rules, or subtle
  typographic hierarchy. Make the primary workspace large and asymmetric;
  make secondary details compact.

## Smell 6: Emoji & icon over-decoration

- **Smell:** Every header, navigation link, and bullet point has an emoji
  prefix: `🚀 Fast Performance`, `✨ Smart Workflows`, `💡 Pro Tip`.
- **Why:** LLMs reach for emojis as a zero-dependency shorthand for
  iconography.
- **Fix:** No emojis in UI controls or headings. If an action or nav item
  needs an icon, use a consistent single-weight icon set (Lucide, Phosphor,
  Heroicons) and make sure the icon adds clarity, not just color.

## Smell 7: Performative marketing copy ("study-group slop")

- **Smell:** Every screen reads like an insecure startup landing page:
  - Verbs: *Elevate, Supercharge, Unleash, Streamline, Empower, Unlock, Transform.*
  - Taglines: "Experience the power of task management with our cutting-edge intuitive interface."
  - Empty syntactical formulas: "It's not just a dashboard — it's your command center."
  - Login screens with seven slogans: "YOUR LANGUAGE SPACE — Thoughtful practice. Your pace. Your progress. Sign in to pick up where you left off."
  - A hint beside a button that repeats the button: [Add a reference] "Add a reference to something whose value you know, then type its value."
  - A disabled button labelled with an instruction: [Select items to import]
- **Why:** RLHF annotators reward enthusiastic, polished-sounding prose. When
  the model doesn't know what a screen does, it fills the void with vacuous
  corporate optimism.
- **Fix:** Write literal, humble, human copy:
  - Bad: "Supercharge your team's velocity with next-generation issue tracking." → Good: "Assign bugs, track progress, and ship updates."
  - Bad: "Welcome back, Alex! ✨ Ready to unleash today's potential?" → Good: "Projects" or "Open Tasks".
  - Bad: [Add a reference] with a sentence explaining it. → Good: [Add a known value] and no sentence.

## Smell 8: The second-order "tasteful AI" trap

- **Smell:** Over-correcting away from generic Tailwind purple into a
  predictable "indie-hacker aesthetic": warm oatmeal/cream paper
  (`#FBF9F5`), editorial serif (Fraunces, Playfair, Cormorant) paired with
  JetBrains Mono, terracotta/clay/sage accents, decorative double slashes
  (`//`) on tech headings.
- **Why:** The counter-trend to slop has itself become a statistical average.
- **Fix:** Match the design language to the actual medium and problem domain.
  An enterprise inventory tracker should not look like a 19th-century
  apothecary catalogue.

## Quick checklist (the filmmaker's rulebook)

Run over the design plan and the built page; each row is a fail when the red
flag shows:

| Check | Pass | Red flag |
|---|---|---|
| Motivation | Every animation, gradient, border communicates state or hierarchy | "It looked too plain without it" |
| Eyebrows | Monospace tags/numbers only for genuine terminal output or serial numbers | `01 // OVERVIEW - ACTIVE` above an H2 |
| Telemetry | Badges only for dynamic, critical, or non-default states | Pulsing dots on static things; `Verified` on internal apps |
| Leakage | Copy discusses the user's task, not the tech stack or prompt history | "Processed client-side in browser", "Built with modern React hooks" |
| Copy voice | Direct, plain-spoken, functional nouns and verbs | Elevate, Unleash, Supercharge, Seamless, Intuitive, Empower |
| Containers | Whitespace and type contrast structure the layout | 12 identical rounded bordered cards on a rigid grid |
| Iconography | Clean monochrome/single-palette icons with functional meaning | Emojis (`✨`, `🚀`, `🔥`) decorating headers and buttons |
