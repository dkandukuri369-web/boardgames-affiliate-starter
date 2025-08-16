# Board Game Affiliate Site — Starter

**What this is:** a tiny static website you can deploy on Netlify. Edit `/admin` to add products with images and affiliate URLs (Amazon/Flipkart).

## Quick start
1. Create a new repo on GitHub and upload these files.
2. In Netlify: Add new site → Import from Git → select your repo. No build command, publish dir `/`.
3. Enable Identity → Registration = Invite only. Enable Git Gateway. Invite your email as a user.
4. Visit `/admin`, log in, edit **Site Settings**, then **Products** → Add item → Publish.
5. Put your site URL in your Instagram bio.

## Notes
- Always use affiliate links from the official portals.
- Keep the disclosure bar visible (you can edit the text in `/data/site.json`).

## Customize
- Edit `/styles.css` for colors/spacing.
- Add categories or search by extending `/index.html` JS and the CMS fields.
