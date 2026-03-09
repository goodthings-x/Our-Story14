# Our Story Modernization Plan (Cursor AI)

Current Phase: Phase 4 in progress — component split + theme extraction hardening

Last changes made:
- Category tabs/header narrow fix: removed section-head box border treatment (including underline rule), expanded top pill-row paddings/gaps, and tuned horizontal-scroll container to avoid top/side clipping while keeping cards and logic untouched.
- Category card visual pass (cards list only): removed left color accent element, upgraded to stronger glassmorphism (g-[var(--surface)]/95, ackdrop-blur-2xl, subtle border/inner glow), promoted first photo to hero cover (5:3) with gradient + glass count badge, refined metadata pills, and switched right actions to compact circular glass icon buttons with hover lift/scale.
- Category list-view premium refresh (cards section only): modern glass cards, larger serif titles, improved description spacing, cover-photo hero with gradient overlay + photo count badge, pill-style status/date chips, and clean right-side Lucide icon actions with hover lift while preserving long-press behavior.
- Category header refined for cleaner, more spacious presentation (glass panel + stronger typography) in cards view.
- Category screens targeted refresh pass (Future Plans/Memories/Trips/etc.): removed the in-view cards filter bar (search input + Newest dropdown + All dropdown) and decoupled category list results from filter/search/date constraints while keeping timeline search intact.
- Removed category-empty-state search-dependent messaging and replaced with clean static empty messaging + add action.
- Gratitude quick fix: sending button label in showGratitudeForm changed to Save Silently ❤️ (styling unchanged).
- Replaced old 5-second partner silent-gratitude auto-delete with a premium Partner Discovery Popup (glass + pink glow) that auto-triggers from existing partnerGratitudeIds flow when new partner gratitude appears on home.
- Added partner discovery actions: Dismiss (hide + delete shared gratitude) and Save Quietly ❤️ (persist partner text into your private silentGratitudes vault array in userPrefs, then remove from shared).
- Added strict yearly silent gratitude limit (1 per calendar year) using userPrefs_ fields: lastSilentSaveYear and silentGratitudes (array of { id, text, createdAt }).
- Updated saveGratitude() to enforce yearly gate before save, persist yearly metadata to user prefs on success, and keep existing shared gratitude write/discovery behavior unchanged.
- Added full-screen confirmation flow for silent gratitude saves: blocked-state modal (I understand / Cancel) when already used this year, and pre-save warning modal (Save Quietly / Cancel) when one save remains.
- Added Silent Gratitude Vault card at the top of Settings with remaining-save status, next-unlock countdown, and private-per-year explanatory text.
- Redesigned only the showGratitudeForm dialog to a fully romantic premium glass style (heavier blur, pink-violet gradient layers, floating glow particles, centered animated heart/sparkles header, spring entrance motion, larger textarea, and premium two-button footer) while preserving all gratitude logic.
- Updated only the showCountdowns top action buttons to premium rounded-full shadcn buttons styled to match header icon-button glass/lift behavior, preserving all existing countdown actions and logic.
- Installed and initialized Tailwind + shadcn/ui + TS/Vite alias setup (including `Toaster` mount in app root).
- Migrated header and bottom nav incrementally with Lucide icons while preserving existing navigation behavior.
- Converted shared confirm dialogs to shadcn-style shells/buttons, then corrected regressions.
- Converted settings sections to card-based blocks and migrated milestones/countdowns shells; fixed the settings visibility regression by keeping `settings-inner` as native container.
- Fixed white-surface regressions by enforcing theme-aware surfaces for settings/home memories and other migrated shells.
- Migrated Home, Browse, Cards/Timeline, and Chat shell containers to conservative shadcn Card wrappers (`bg-transparent`, `ring-0`, `shadow-none`) without changing Firebase/data/chat logic.
- Converted login surface from legacy CSS shell to Tailwind + shadcn (`Card`, `Input`, `Button`) while keeping auth behavior unchanged.
- Migrated emoji picker, gratitude form, and badge modal overlays to shadcn `Dialog` with Tailwind classes and unchanged state handlers.
- Replaced remaining inline SVG icons in this slice with Lucide (`Check`, `Grid2x2`).
- Migrated onboarding overlay flow to shadcn `Dialog` + Tailwind and added subtle Framer Motion step transitions (`AnimatePresence` + `motion`) without changing onboarding step logic.
- Migrated transient top-layer UI (`save`, `error`, `poke`, `undo`, `offline`, `install`) from legacy CSS classes to Tailwind + shadcn surfaces/buttons while preserving existing state and handlers.
- Migrated bottom navigation shell/buttons to Tailwind + shadcn (`Button`/`Badge`) with unchanged navigation handlers and active-state logic; header intentionally left untouched for separate pass.
- Migrated settings panel opener action cards/buttons ("Write love note" and "Appreciate something") to Tailwind + shadcn `Button` styling with unchanged handlers and navigation behavior.
- Added header stability hardening by introducing shared `--header-h` CSS variable and wiring both header spacer + sticky tabs offset to the same value (no header visual rewrite yet).
- Applied header visual-only modernization while preserving fixed/grid/safe-area behavior: refined glass surface, border/shadow depth, and normalized icon/back/title touch paddings to reduce layout jitter risk.
- Pushed header to Tier-1 premium glass style while preserving structure/safe-area/fixed positioning: stronger scroll-aware blur/background, gradient bottom hairline, elevated icon buttons, and subtle title micro-motion/typography lift.
- Applied tabs-row visual modernization (wrapper + tab button classNames only): added glass/blur/border/shadow styling while keeping sticky/top/z-index, tab logic, active/count/icon behavior unchanged.
- Applied typography + spacing polish (home/cards/detail/chat priority): larger readable body text, serif display titles, softer line-height, slightly rounder corners, and wider spacing via Tailwind class additions without changing layout structure or tab/header logic.
- Migrated Settings → "Your relationship" controls to Tailwind/shadcn (`Input`, `Button`, styled reminder toggle row) while keeping anniversary/reminder/notification handlers and save behavior unchanged.
- Finished Settings "View" block by converting legacy `scheme-btn` controls (Default view + Appearance) to shadcn `Button` variants with unchanged handlers.
- Finished Settings "Theme" block modernization by replacing legacy swatch/custom-color row classes with Tailwind-style button/row controls and safer inline color usage.
- Replaced remaining inline SVG markup with Lucide icons across settings export, cards photo hints, chat context actions, chat composer actions, and upload affordances.
- Continued settings modernization by converting Profile Pulse Color controls and Custom Categories rows to shadcn/Tailwind-style controls, reducing legacy class usage and inline style dependence while preserving all save/edit/remove handlers.
- Finished Settings "Share & data" block modernization: migrated invite panel/copy/share/export controls to shadcn `Button`/`Input`, and cleaned custom category edit input styling.
- Reduced additional inline `style={{...}}` usage outside settings via safe className replacements (hidden file inputs, cursor/margin/typing indicator styling), with behavior unchanged.
- Extracted theme token constants into `src/lib/themes.ts` and switched `App.jsx` to shared imports (`THEMES`, `LIGHT_PALETTE`, `CUSTOM_THEME_DEFAULTS`, `CUSTOM_COLOR_LABELS`) without changing theme behavior.
- Removed highest-density inline-style clusters first: random memory modal styles, confirm dialog styles, countdown form max-width style; plus converted settings/cards color swatches to CSS-variable + Tailwind class patterns where safe.
- Current inline style count reduced further (now 54 in `App.jsx`), with `globalStyles` still present (3 injections) for remaining legacy sections.
- Revamped Settings visual language away from harsh white glass overlays to theme-surface driven panels/controls (`var(--surface)` / `var(--surface2)` + subtle accent hover borders) while preserving all settings handlers and layout behavior.
- Continued largest-cluster cleanup sequence: removed cards/timeline color + status inline object styles via CSS-variable class patterns, cleaned detail view status/progress inline styles, and converted loading skeleton/fallback inline style block to Tailwind classes.
- Inline style count in `App.jsx` is now down to 33 (from 54 this pass), with `globalStyles` injections still present (3) for remaining legacy CSS sections.
- Continued ordered burn-down: migrated home/browse dynamic color cluster to CSS-variable class patterns, replaced tab-active inline style objects with class-based active states, and removed form/media utility one-off inline styles (audio sizing, form-row flex, add/save color buttons, skeleton wrappers).
- Pruned dead legacy settings selectors from `globalStyles` that were superseded by Tailwind/shadcn classes (scheme/invite/custom-category/export/theme utility blocks) to reduce style conflicts.
- Inline style count in `App.jsx` is now down to 21 (from 33 this pass); `globalStyles` injections still present (3) for remaining section-by-section removal.
- Verified latest slice with lint + build (`npm run build` passing).
- Continued Phase 4 cleanup with another safe conversion pass in `src/App.jsx`: removed additional static inline styles from countdown empty state, tabs active accent states (All + Timeline), chat send button accent, voice-note audio sizing, add/edit form row flex wrappers, and auth-checking skeleton wrapper/layout.
- Kept behavior-critical dynamic style bindings intact (category/theme/custom-color/progress variables) to avoid regressions while listeners/chat/voice/HEIC/data flow remain unchanged.
- Inline style footprint reduced further (now 26 total `style=` occurrences including dynamic bindings and style-tag injections); next pass should target dynamic color/progress bindings via component extraction and CSS-variable wrappers before removing remaining `globalStyles` injections.
- Removed all JSX `<style>{globalStyles}...` injections from `App.jsx` and replaced them with a one-time global style mount helper (`ensureGlobalStylesMounted`) plus root CSS-variable syncing via `useEffect`, preserving existing theme behavior and legacy class rendering.
- Added small dynamic-style adapters (`VarScope`, `ColorText`, `WidthFill`) and migrated remaining category/theme/progress/pulse dynamic bindings behind those wrappers, removing direct inline style usage across runtime UI call-sites.
- Completed the immediate follow-up step in the same pass: converted timeline/card/theme swatch dynamic style call-sites to wrapper-based CSS-var wiring and retained behavior for Firebase listeners, chat, poke, badges, gratitudes, voice notes, and HEIC flows.
- Runtime check complete: lints clean for `src/App.jsx` and `npm run build` passing.
- Continued next migration slice in `src/App.jsx`: converted overlay/form shell surfaces (`form-overlay`, `detail-card`, `confirm-card`, `long-press-menu`, `form-card`, `back-btn-overlay`, `lightbox`, `lightbox-close`) to explicit Tailwind-driven glass/spacing/border/shadow classes while keeping existing state handlers and modal logic unchanged.
- Updated confirm dialog action button styling from legacy class dependency to direct shadcn `Button` class variants for keep/delete actions.
- Runtime check complete for this slice: lints clean and `npm run build` passing.

Phase 1 (header spatial glass + typography + floating icons) completed:
- Multi-layer glass: outer translucent (bg-black/25 or bg-background/75 scrolled) + inner content area with radial-gradient bright strip and subtle inset highlight (box-shadow inset)
- Stronger backdrop-blur-xl (24px) + SVG feTurbulence noise overlay for grain texture
- header-inner div: radial-gradient ellipse at top for brighter content area, rounded-b-2xl, inset highlight
- header-grain div: feTurbulence SVG, mix-blend-overlay, low opacity for subtle noise
- header-bar: upgraded box-shadow (depth) + border styling, transition preserved
- Typography: larger serif title (text-3xl md:text-4xl), tracking-tight/-0.02em, subtle scale on scroll (scale-[1.02] when scrolled)
- Floating icon buttons: NavIconButton + header-back with elevation shadow, hover lift (-translate-y-0.5), inner glow (inset shadow with accent), hover scale (105)

Phase 0 (button fixes) completed:
- Replaced btn-cancel, btn-save with shadcn Button (outline/default variants)
- Replaced micro-btn with shadcn Button (outline/destructive variants)
- Replaced upload-btn, voice-record-btn with shadcn Button
- Replaced love-note-btn, cd-add-btn, add-btn, action-btn with shadcn Button
- Replaced browse-add-btn, long-press-btn, btn-close-settings with shadcn Button
- Added touch-manipulation to shadcn Button base component
- VarScope + Button wiring for dynamic accent colors (form Save, add-btn, browse-add-btn)
- globalStyles/ensureGlobalStylesMounted retained (layout/structure still depends on legacy CSS)

Next task:
- Continue Phase 4 extraction by moving overlay/login/header-nav chunks from `src/App.jsx` into feature components with prop-only wiring (no behavior changes).
- Create and use `lib/themes.ts` for theme constants/types and centralize theme mapping logic.
- Remove remaining `globalStyles` dependencies incrementally by converting legacy class sections to Tailwind and shadcn primitives.
- Replace remaining inline SVG icons with Lucide where safe.
- Add Framer Motion to shell transitions only (no interaction logic rewrites).
- Keep Firebase listeners, chat interactions, badges, poke, gratitudes, HEIC upload, and all existing data flow unchanged.

Key rules for every future Composer chat:
- Always reference @cursor-plan.md and @lib/themes.ts @components/*
- Never paste the full old App.jsx again
- Only edit files I explicitly @mention
- Keep every Firebase listener, voice notes, HEIC converter, badges, poke, gratitudes, and chat exactly as they work today
- Use shadcn/ui + Lucide + Framer Motion everywhere
- Output only the files that changed + a short summary

Project status: Modern Tailwind + shadcn migration actively continuing; legacy CSS removal in progress.
