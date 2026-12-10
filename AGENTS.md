<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

- The ELLES site lives as static files in public/elles (index.html, app.js, style.css, assets/); / redirects there. Why: imported as-is from GitHub Pages.
- Every chapter reads page by page with the typewriter system; illustrations/animations are full pages listed in chapterMedia in public/elles/app.js (no SVG scenes). Why: user wants one reading system for all chapters.
- Reader history stores text offsets and media-state snapshots for both text and illustration pages; arrows cancel active typing/speech before changing one page. Why: backward/forward navigation must not skip interleaved media or wait for typing.
- Place chapter media after the complete paragraph describing its scene in both reader renderers. Why: illustrations must follow, never anticipate, the matching passage.
- Cinema loads its CDN video only when opened, uses an inline looping player in a viewport-sized overlay with optional browser fullscreen, and unloads on close. Why: mobile tap-to-close must work without native video controls or background playback.
- Sort numbered chapter buttons by nonempty chapter content, then numeric chapter value, moving each comment link with its chapter; initialize the menu after all chapter texts and keep the initial HTML in the same order. Why: published chapters come first even before scripts load or when button state is stale.
- Keep the diamond shop in the static ELLES reader and share its balance display with the existing unlock dialog; never credit diamonds or grant membership from a purchase-button click. Why: real payments and admin balances require verified accounts and server-side payment confirmation.
- Keep wallet balances and cinema unlocks in Lovable Cloud, with owner-only reads and authenticated atomic RPC writes; initial admin grants require a verified email and a one-time protected reservation. Why: browser storage must not grant spendable credits or admin roles.
- The static reader communicates with the same-origin wallet-bridge route by parent/source-checked messages containing no tokens; account sign-in lives at /auth. Why: the imported static files cannot import the generated bundled Cloud client directly.
- Keep the diamond balance/shop button immediately after Instagram in the title actions, showing only the live quantity and 💎. Why: the balance belongs in the upper bar, not the lower menu.
