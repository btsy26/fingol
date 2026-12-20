# AGENTS.md: Harta (Multi-Asset Financial Goal Tracker)

## What this is
A **single-file static web app** (`index.html`). The user explicitly requires: no build step and no Node.js, deployable by dragging the folder onto Netlify Drop. Keep it that way. Do not introduce bundlers, frameworks, or package.json.

## Files
- `index.html`: everything: `<style>` (design tokens in `:root`), markup (dashboard, 3 bottom sheets, PIN lock), and one `<script>`.
- `supabase/schema.sql`: `public.goals` table, a check constraint pairing asset type with currency, public CRUD RLS policies, and grants. It is idempotent.
- `netlify.toml`: publish `.` with no build command.

## Script layout (top → bottom in index.html)
1. **Config**: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_TABLE`. Empty values mean Demo mode.
2. **Domain constants**: `ASSET` (type → key/label/color/icon/allowed currencies), `CUR` (symbol, decimals, quick chips), `ICONS` (an allow-list of Lucide names; unknown icons are normalized away).
3. **Utils and formatting** (`id-ID` locale; `.` is the thousands separator and `,` the decimal separator).
4. **Spring physics**: `makeSpring()` simulates a damped spring and emits a CSS `linear()` easing. It is written to `--spring`, `--spring-soft` and their durations, with cubic-bezier fallbacks.
5. **FX**: `loadFx()` fetches `open.er-api.com/v6/latest/USD` and stores rates as **X → IDR** in `fx.rates`. It falls back to the localStorage cache, then to `FALLBACK_RATES`, and refreshes every 10 min.
6. **Stores**: `DemoStore` (localStorage, seeds sample data) and `SupaStore` share one async interface: `list/create/update/remove`. `Store` picks between them. `normalize()` sanitizes every row.
7. **Render**: hero, pills, and list. Rolling numbers come from `rollTo(el, text)`.
8. **Inputs**: `attachMoney()` formats live and treats a typed `.` as the decimal separator for currencies with decimals. `renderChips()` handles quick chips.
9. **Sheets**: `openSheet(root, fromEl?)` runs a FLIP shared-element animation when given a card. `closeSheet()` is the fast exit. `enableSheet()` adds drag-to-dismiss.
10. **Form, Detail, Settings, PIN, boot**.

## Data semantics (important)
- `target_dana` is **always IDR**.
- `modal_awal` and `dana_terkumpul` are in the goal's `mata_uang`. The IDR value is `dana_terkumpul * fx.rates[mata_uang]`.
- Savings (Tabungan/Valas): deposits and withdrawals change `modal_awal` and `dana_terkumpul` together.
- Invest (Bond/Stock): *Setor Modal* adds the amount to both; *Update Nilai Pasar* sets only `dana_terkumpul`. P/L % = `(dana_terkumpul − modal_awal) / modal_awal`.
- Allowed currencies: Tabungan = IDR; Valas = USD/SGD/KRW; Bond/Stock = IDR/USD. The app (`ASSET`) and the SQL constraint must agree.

## Conventions
- The UI copy is Indonesian.
- Animate only `transform` and `opacity`. The exceptions are the morph button's width and the allocation bar's flex-grow.
- Every JS animation (WAAPI) must check `REDUCED.matches`. The CSS has a global `prefers-reduced-motion` override.
- Escape user text with `esc()`. Icon names come only from the `ICONS` allow-list.
- After injecting markup that contains `<i data-lucide>`, call `icons()`.

## Non-obvious decisions
- Persistence uses the user's own Supabase project (or localStorage), because the app must run as a pure static file with no server.
- The PIN is a client-side view lock: a SHA-256 hash in localStorage. It is not real security, and the README says so.
- The apple-touch-icon PNG is generated at runtime on a canvas, because iOS ignores SVG touch icons.
