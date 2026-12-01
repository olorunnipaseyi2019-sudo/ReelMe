# Reelme: movies that fit your personality

A static web app (HTML + JS) hosted free on **GitHub Pages**, with a free **Supabase** backend
(accounts + cloud-synced profiles) and **TMDB** for fresh movies and "where to watch" data.

```
index.html            the app
config.js             your keys go here
supabase-schema.sql   database table, security rules, delete-account function
README.md             this guide
```

GitHub Pages can only serve static files, so Supabase is the backend. It gives you
login, a Postgres database and security rules without running a server.

---

## Step 1. Create the Supabase backend (about 5 minutes)

1. Sign up at https://supabase.com and click **New project**. Pick a name, set a database password (save it) and choose a region close to your users.
2. When the project is ready, open **SQL Editor > New query**, paste everything from `supabase-schema.sql`, and click **Run**. You should see "Success".
3. Open **Project Settings > API Keys**. Copy:
   - the **Project URL** (looks like `https://abcdxyz.supabase.co`)
   - the **anon** key. If you only see a "publishable" key, open the **Legacy API keys** tab and copy the `anon` one. (Or bump the Supabase script version in `index.html`, see "Troubleshooting".)
   Never copy the `service_role` key into the app.

## Step 2. Get a TMDB key (about 3 minutes)

1. Sign up at https://www.themoviedb.org, then go to **Settings > API** and request a free key (choose "Developer", personal use).
2. Copy the **API Key** (the short v3 one).

This switches on live recent movies, real posters and real "streaming on…" info per country. Without it, the app falls back to the built-in list of 33 movies.

## Step 3. Fill in config.js

```js
window.REELME_CONFIG = {
  SUPABASE_URL: "https://abcdxyz.supabase.co",
  SUPABASE_ANON_KEY: "eyJ...your anon key...",
  TMDB_KEY: "your tmdb v3 key"
};
```

## Step 4. Publish on GitHub Pages

1. On https://github.com click **New repository**. Name it (for example `reelme`), set it **Public**, and create it.
2. Click **Add file > Upload files**, drag in `index.html`, `config.js`, `supabase-schema.sql` and `README.md`, then **Commit changes**. Files must sit at the top level, not inside a folder.
3. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/reelme/`.

## Step 5. Tell Supabase about your site (important)

In Supabase open **Authentication > URL Configuration**:
- **Site URL**: `https://YOUR-USERNAME.github.io/reelme/`
- **Redirect URLs**: add the same URL (and `http://localhost:3000` if you test locally).

Without this, confirmation and password-reset emails will link to the wrong place.

## Step 6. Test it

- Open your live URL, finish the quiz, and create an account. If email confirmation is on (default), confirm via the email, then log in.
- Save a movie, then open the site in another browser and log in. Your profile and watchlist should load.
- Try **Forgot password**, **Change password**, **Sign out** and **Delete my account & data**.

---

## Good to know

- **Your repo is public, so config.js is public.** That is fine for the Supabase anon key, because the security rules in `supabase-schema.sql` mean each user can only read and write their own row. The TMDB key is free and read-only, but others could copy it and use up your quota. If that worries you, move TMDB calls into a Supabase Edge Function.
- **Emails:** Supabase's built-in email sender has a very low hourly limit. For real launches, add your own SMTP (Resend, Brevo, etc.) under **Authentication > SMTP**. For quick testing you can turn off **Confirm email** under **Authentication > Providers > Email**.
- **Free tier:** Supabase pauses free projects after about a week of no activity. Open the dashboard and click Restore if that happens.
- **TMDB attribution** is required and already shown in the app: "This product uses the TMDB API but is not endorsed or certified by TMDB."
- **Where to watch** comes from TMDB (powered by JustWatch). Netflix, Prime and Disney+ buttons are search links, and the "Find anywhere" button links to the title's real availability page when TMDB has it.
- **Privacy:** the app stores the profile you enter (name, answers, saved films). Add a short privacy note before sharing widely.

## Troubleshooting

- **Blank cloud features / no sign-up buttons:** `config.js` is empty or has a typo. Check the browser console (F12).
- **"Invalid API key" or "invalid JWT":** you probably pasted a publishable key. Use the legacy `anon` key, or change `@2.45.4` in the Supabase `<script>` tag in `index.html` to a recent version from https://www.npmjs.com/package/@supabase/supabase-js (pick one at least two weeks old).
- **Profile doesn't sync:** make sure the SQL ran with no errors and you are logged in (Profile tab shows "Synced as…").
- **Email link opens the wrong page:** fix Step 5.
- **Movies look the same:** the TMDB list is cached once a day.
