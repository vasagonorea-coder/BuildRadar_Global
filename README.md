# BuildRadar Global
## Run
Node 18+: `npm install`, then `npm run dev`. Production: `npm run build` (output in `dist/`).

## Deploy (no computer needed beyond a browser)
1. Upload the unzipped files to a GitHub repository (keep the folder structure).
2. In Vercel or Netlify, import the repository. Build command `npm run build`, output `dist`.
3. Add variables from `.env.example` if needed, then redeploy.

## Pi App Studio
Paste your HTTPS link into Pi App Studio's external AI flow, then give its copy-paste prompts to your AI tool.
This app only initialises the Pi SDK: no Pi login or payments yet.

## Live chat (Supabase SQL editor)
```sql
create table messages(id bigint generated always as identity primary key, room text not null check (char_length(room)<40), author text not null check (char_length(author) between 2 and 24), body text not null check (char_length(body) between 1 and 500), created_at timestamptz default now());
alter table messages enable row level security;
create policy "read" on messages for select using (true);
create policy "write" on messages for insert with check (true);
```
This chat is anonymous: add sign-in, rate limits and moderation before a public launch.

## Real data
Set `VITE_DATA_API_URL` to your own backend (format: see `src/data/seed.json`).
