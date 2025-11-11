# She Rose From Fire — Static Site

This is a ready-to-deploy static website for **sherosefromfire.com**. No build tools required.

## Deploy on Vercel (no code needed)
1) Go to https://vercel.com and log in.
2) Click **Add New… → Project**.
3) Choose **“Import a Git Repository.”** If you don't use GitHub yet, click **“Import Third-Party Git Repository”** and follow the prompts to create one — or create a new GitHub repo and upload these files (index.html, styles.css).
4) Once the repo is connected, Vercel will detect a **static site** automatically. Click **Deploy**.
5) After deploy, visit **Settings → Domains** in your project and add `sherosefromfire.com`.
6) In **Namecheap → Advanced DNS**, set:
   - **A Record** host `@` → value `76.76.21.21`
   - **CNAME** host `www` → value `cname.vercel-dns.com`
7) Wait a few minutes, then your site will be live at `https://sherosefromfire.com` with free SSL.

## Customize
- Replace the YouTube link in the **Video** section.
- Replace placeholder testimonials.
- Update the Formspree endpoint in the booking form action when you create one.
- Update the contact email if needed.
