# Project tracker

A personal project tracker: every project's next step, what it costs, and what you've spent.
It's a plain web page hosted free on GitHub Pages, with your data in your own free Supabase database.
It syncs live between all your devices, keeps working offline, and can be installed on a phone.

## One-time setup

**1. Create the database table (Supabase)**
In your Supabase project, open **SQL Editor**, click **New query**, paste everything from `setup.sql`, and click **Run**.

**2. Connect the app to the database**
In Supabase, open **Project Settings > API Keys** and copy the **publishable key** (starts with `sb_publishable_`).
Your **Project URL** (`https://<something>.supabase.co`) is under **Project Settings > Data API**.
Put both into `config.js`. The publishable key is designed to be public; sign-in and row level security protect your data.

**3. Turn on the website (GitHub)**
In this repository: **Settings > General > Danger Zone > Change visibility > Public** (free Pages needs a public repo; no project data is stored here).
Then **Settings > Pages**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and Save.
After a minute the app is live at `https://<your-github-name>.github.io/project-tracker/`.

**4. Let sign-in links come back to the app (Supabase)**
**Authentication > URL Configuration**: set **Site URL** to the address from step 3, and add the same address under **Redirect URLs**.

**5. Sign in and bring in your projects**
Open the app, enter your email, and click the link Supabase emails you.
Click **Import backup** at the bottom and pick `projects-backup.json`.

**6. Lock it to just you (Supabase)**
**Authentication > Sign In / Providers**: turn off **Allow new users to sign up**. You stay signed in on each device.

**7. On your phone**
Open the address, sign in, then use **Add to Home Screen** (Safari share menu, or the Chrome menu).

## Good to know
- **Backups:** **Export backup** downloads all your projects as a file. **Import backup** restores one (same projects are replaced, others are added).
- **Offline:** changes made offline are kept on that device and sync automatically when you reconnect.
- **Free tier pause:** Supabase pauses free projects after about a week with no use. Your data is kept; open the Supabase dashboard and click **Restore project**.
