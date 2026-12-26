DELTAWAVE MEDIA HUB — WEBSITE WITH OWNER PUBLISHING DASHBOARD

Includes public pages, sample photography, WhatsApp contact, News & Updates page, Decap CMS admin interface at /admin/, and editable post content.

ADMIN SETUP IS NOT COMPLETE UNTIL CONNECTED TO GITHUB AND AUTHENTICATION IS CONFIGURED:
1. Create/sign in to GitHub: https://github.com/
2. Create a repository named deltawave-media-hub.
3. Upload the CONTENTS of this ZIP into that repository.
4. Edit admin/config.yml and replace YOUR_GITHUB_USERNAME with your exact GitHub username.
5. Connect the repository to Netlify using Add new site > Import an existing project. Publish directory is the repository root; no build command.
6. Configure GitHub OAuth authentication for Decap CMS following https://decapcms.org/docs/github-backend/
7. Open https://YOUR-SITE.netlify.app/admin/ to log in.
8. Publish posts under News & Updates. Images upload into assets/uploads and published posts appear on news.html.

SECURITY: Keep admin access limited to the owner. Never share GitHub tokens, OAuth secrets or passwords in chat.
NOTE: Netlify Git Gateway is deprecated for new setups, so this starter uses Decap's GitHub backend, which requires OAuth authentication configuration.
