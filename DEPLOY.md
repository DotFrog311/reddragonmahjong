# Deploying Red Dragon Mahjong on GitHub Pages

This site is a single static page — pure HTML, no build step, no servers.
GitHub Pages will host it for free, forever, with HTTPS, and you only have to
point your Squarespace-registered domain at it once.

Total ongoing cost: **$0/month** (just your annual domain renewal at Squarespace).

---

## Step 1 — Put the files in a GitHub repo

You should have these files locally:

```
index.html
favicon.svg
og-image.svg
robots.txt
CNAME            ← contains: reddragonmahjong.com
```

1. Sign in to https://github.com.
2. Create a new repository — name it anything you like, e.g. `reddragonmahjong`.
   Make it **public** (private repos can't use Pages on the free plan).
3. Click **uploading an existing file** on the new repo's empty page.
4. Drag all five files into the upload area and click **Commit changes**.

> If you prefer the command line, `git init && git add . && git commit -m "initial" && git push` works the same way.

---

## Step 2 — Turn on GitHub Pages

1. In the repo, go to **Settings** → **Pages** (left sidebar).
2. Under **Source**, choose **Deploy from a branch**.
3. Pick branch **main** and folder **/ (root)**, then click **Save**.
4. Wait ~1 minute. GitHub will give you a URL like
   `https://your-username.github.io/reddragonmahjong/` — open it to confirm
   the site loads. (Styling, fonts, the gold dragon tile — all of it should look correct.)

---

## Step 3 — Tell GitHub about your domain

Still on the **Settings → Pages** screen:

1. In the **Custom domain** box, type `reddragonmahjong.com` and click **Save**.
2. GitHub will start checking DNS — that's expected to fail until you do Step 4.
3. Check **Enforce HTTPS** once it becomes available (usually within an hour
   after DNS is correct).

The `CNAME` file in your repo already contains `reddragonmahjong.com`, so this
should "stick" automatically.

---

## Step 4 — Point your Squarespace domain at GitHub

This is the only part that touches Squarespace. The current Squarespace
"domain only" account works fine — you don't need a Squarespace website plan.

1. Sign in at https://account.squarespace.com.
2. Open **Domains** → click `reddragonmahjong.com` → **DNS** (or
   "DNS Settings").
3. **Remove** any existing A or CNAME records for `@` and `www` that
   Squarespace added by default (parking page, etc.).
4. **Add four A records** for the apex (`@`) pointing to GitHub's IPs:

   | Host | Type | Value           |
   |------|------|-----------------|
   | @    | A    | 185.199.108.153 |
   | @    | A    | 185.199.109.153 |
   | @    | A    | 185.199.110.153 |
   | @    | A    | 185.199.111.153 |

5. **Add one CNAME record** for `www`:

   | Host | Type  | Value                          |
   |------|-------|--------------------------------|
   | www  | CNAME | your-username.github.io.       |

   (Replace `your-username` with your actual GitHub username. Some DNS panels
   want the trailing dot, some don't — Squarespace's UI will normalize it.)

6. Save.

DNS changes usually propagate in 5–30 minutes, but can take up to 24 hours.

---

## Step 5 — Verify

After DNS has propagated:

- Open https://reddragonmahjong.com — site should load.
- Open https://www.reddragonmahjong.com — should redirect to the apex.
- Back on **GitHub → Settings → Pages**, the green check next to your
  custom domain should appear, and **Enforce HTTPS** should be checkable.

That's it. The site is live.

---

## Making changes later

Edit `index.html` directly in the GitHub web UI (pencil icon → edit → commit).
Pages rebuilds within 30–60 seconds. No deploy command needed.

For bigger edits, clone the repo locally:

```bash
git clone https://github.com/your-username/reddragonmahjong.git
# edit files
git add . && git commit -m "update rules section" && git push
```

---

## Things to update before going live

Open `index.html` in any text editor and change:

- `hello@reddragonmahjong.com` — set to a real inbox you'll actually read.
  (Squarespace can forward `hello@` to your personal address from the same
  domain panel — look for "Email Forwarding".)
- The "OC Hong Kong Mahjong Circle" club card — replace with real club
  details, or remove it entirely until you have a real listing.
- The footer copyright line if you want a different attribution.

---

## If you ever outgrow GitHub Pages

The same files work on Cloudflare Pages, Netlify, Vercel, or any static host
— just upload them. Nothing in this site depends on GitHub specifically
(other than the `CNAME` file, which other hosts ignore).
