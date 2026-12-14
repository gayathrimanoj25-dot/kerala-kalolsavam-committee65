STATE KALOLSAVAM TROPHY COMMITTEE — EDITABLE FRONTEND PACKAGE

WHAT THIS PACKAGE CONTAINS
- index.html: bilingual public website (English / Malayalam)
- data/site.json: site text, 2027 event details and committee members
- data/winners.json: district winners
- data/updates.json: daily event updates
- data/gallery.json: photo captions and image paths
- data/archive.json: yearly archive
- .pages.yml: Pages CMS editing forms
- assets/kalolsavam-trophy.jpg: trophy photograph

CONTENT MANAGEMENT DESIGN
This site is a static frontend. Pages CMS provides the editing interface and stores content in GitHub.
Editors do not need to edit HTML or know Git. They use forms for the content exposed in .pages.yml.

IMPORTANT PUBLISHING APPROVAL DESIGN
To keep changes private until an administrator approves them:
1. Keep the public production branch as `main`.
2. Create a separate branch named `editorial`.
3. Connect the public hosting service to deploy ONLY `main`.
4. Configure the Pages CMS project to work on `editorial`.
5. Protect `main` in GitHub so direct pushes are blocked and only an administrator can merge approved changes.
6. Editors save their content updates to `editorial`. They do not become public until the administrator reviews the changes and merges editorial changes into main.
7. Invite four committee members as Pages CMS collaborators by email. They do not need GitHub accounts.
8. Keep the administrator as the GitHub repository manager.

NOTE ABOUT PERMISSIONS
Pages CMS supports email-invited collaborators. Its custom branch/collection roles are a hosted Pro feature. A protected production `main` branch is still important. For strict branch-level restriction of the four editors, configure a Pages CMS role limited to `editorial` and content collections (Pro feature), or use an equivalent reviewed pull-request process. Do not give editors GitHub write access to the protected production branch.

SETUP CHECKLIST
[ ] Upload/commit the contents of this folder to the existing GitHub repository root.
[ ] Confirm `index.html`, `.pages.yml`, `data/` and `assets/` are at the repository root.
[ ] Create the `editorial` branch from `main`.
[ ] Connect a static host (for example Cloudflare Pages) to the GitHub repository and set production branch to `main`.
[ ] Create the Pages CMS project from the repository at https://app.pagescms.org/
[ ] Make sure the Pages CMS project is editing the `editorial` branch.
[ ] Test editing data/site.json and verify it changes the public page only after admin approval/merge to `main`.
[ ] Invite the four editors from Pages CMS → Collaborators.

HOW TO ADD A DISTRICT WINNER
In Pages CMS → District winners:
- Add an item.
- Enter year, district in English and Malayalam, position and points.
- Tick “Officially confirmed” only after the committee confirms the result.
- Save to the editorial branch.
- Admin reviews and merges the approved update into main.

HOW TO ADD PHOTOS
In Pages CMS → Photo gallery:
- Add an item and upload the photograph.
- Add English and Malayalam captions and the competition year.
- Save, then have the administrator approve the change.

LANGUAGE
The site has English and Malayalam display controls at the top. Editable content has separate English and Malayalam fields.

IMPORTANT
This package is the prepared frontend and CMS configuration. It is not yet connected to your GitHub repository, Pages CMS account, hosting account, or editor email addresses. Those connections and invitations must be completed by the account owner. Never share passwords or access tokens in chat.
