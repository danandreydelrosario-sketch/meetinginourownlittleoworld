# Setting up "Meeting in Our Own Little World"

## Run it on your computer
1. Install Node.js 20 or newer (or Bun).
2. In this folder: `npm install` (or `bun install`), then `npm run dev`.

## Settings the site needs (never put these in the code)
Set these as private environment variables wherever you host the site:

| Name | What it is |
| --- | --- |
| `SITE_PASSWORD` | The shared password visitors type at the door. |
| `SESSION_SECRET` | Any random text of 32+ characters; keeps visitors unlocked. |
| `SUPABASE_URL` | Address of the backend that stores the diary, photos, notes and song. |
| `SUPABASE_PUBLISHABLE_KEY` | Public key of that backend. |
| `SUPABASE_SERVICE_ROLE_KEY` | Private key of that backend (server only). |

The included `.env` holds only the public address and public key of the
Lovable Cloud backend this site was built with. The private key of that
backend cannot be exported, so:

- Publishing from Lovable: nothing to set up, everything is already in place.
- Hosting somewhere else: create your own Supabase project, run
  `drizzle/migrations/0000_create_memories_tables.sql` in it, create a private
  storage bucket named `memories`, and use that project's address and keys
  above (also in `.env` as `VITE_SUPABASE_URL` / `VITE_SUPABASE_PUBLISHABLE_KEY`).
  Content already saved on the Lovable version is not inside this zip.

## Build for publishing
`npm run build`
