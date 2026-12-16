# Ground Collapse · Dashboard

The admin dashboard for the Ground Collapse game: player stats, per-level difficulty, notifications and game settings.
It is one static page (`index.html`) that talks to the game's Supabase database.

- The key in the page is Supabase's public *publishable* key. It is safe in a web page: the database's row-level security
  lets anyone read the game settings, and only the signed-in admin change them or read player data.
- The first account that signs in becomes the admin.
