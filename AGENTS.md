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

## Project rules

- Access is one shared password, no accounts: the unlock flag lives in an encrypted cookie session (`src/lib/gate.server.ts`). Why: the owner invites people by sharing the password.
- All saved content is read and written only through server functions in `src/lib/memories.functions.ts`, each calling `requireUnlocked()` first; tables have RLS on with no policies and files sit in a private bucket. Why: without accounts, the browser must never reach the data directly.
- Files go up through one-time signed upload targets and come back as signed links made on the server. Why: keeps the bucket private while avoiding large uploads through server functions.
- Pages behind the password live under `src/routes/_gated/`; `/` is the password door. Why: one layout guards the UI and keeps the music playing across pages.
- The site name and tagline come from `src/site.ts` only. Why: one place to rename.
