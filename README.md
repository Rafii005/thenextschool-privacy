# The Next School — Privacy Policy (GitHub Pages)

This folder contains a ready-to-publish Privacy Policy for **The Next School** app (`com.app.thenextschool`), covering **Parent** and **Teacher** flows.

## Files

- `index.html` — Privacy Policy page (upload/use this for Play Store URL)

## Option A — New private/public GitHub repo (recommended)

### 1) Create a new GitHub repository
1. Open [https://github.com/new](https://github.com/new)
2. Repository name example: `thenextschool-privacy`
3. Visibility: **Public** (required for free GitHub Pages on user/org repos unless using a paid plan)
4. Do **not** add README/license if you will push this folder as-is
5. Click **Create repository**

### 2) Upload and push this policy

From your Mac Terminal:

```bash
cd /Users/rafi/Documents/flutter_projects/school_management_system/privacy-policy

git init
git add index.html README.md
git commit -m "Add The Next School privacy policy"

# Replace YOUR_GITHUB_USERNAME with your GitHub username
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/thenextschool-privacy.git
git push -u origin main
```

### 3) Enable GitHub Pages
1. Open the repo on GitHub
2. Go to **Settings → Pages**
3. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**
4. Click **Save**
5. Wait 1–2 minutes

### 4) Your live Privacy Policy URL
It will look like:

```text
https://YOUR_GITHUB_USERNAME.github.io/thenextschool-privacy/
```

Use this URL in:
- Google Play Console → App content → Privacy Policy
- App in-app Privacy Policy link (if needed)

---

## Option B — GitHub website UI only (no Terminal)

1. Create repo `thenextschool-privacy` (Public)
2. Click **Add file → Upload files**
3. Upload `index.html`
4. Commit
5. Enable Pages as in Option A (Settings → Pages → main / root)

---

## Play Store checklist

- [ ] Replace contact email in `index.html` if needed (`privacy@thenextschool.app`)
- [ ] Confirm app name and package ID are correct
- [ ] Open the live URL in browser and verify it loads on mobile
- [ ] Paste the live URL into Play Console Privacy Policy field

## Important notes

- Keep the repo **Public** so Play reviewers and users can open the link.
- If you rename the repo, the Pages URL will change.
- Custom domain is optional (GitHub Pages → Custom domain).
