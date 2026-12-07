# VikaaTech

Smart QR/NFC business pages. Hosting + Firestore on Firebase, auto-deploy via GitHub Actions.

## Folder
- `public/index.html`  : company website (vikaatech.in)
- `public/app.html`    : shop owner login + dashboard + public shop page (/shop/<name>); QR link: ?src=qr, NFC link: ?src=nfc
- `public/admin.html`  : admin panel
- `firestore.rules`    : database rules
- `.github/workflows/deploy.yml` : push to `main` => auto deploy

## One-time setup (GitHub se auto deploy)
1. Google Cloud Console -> IAM & Admin -> Service Accounts -> Create: name `github-deploy`.
   Roles: **Firebase Admin** + **Service Usage Consumer**.
2. Us account -> Keys -> Add key -> JSON. File download hogi.
3. GitHub repo -> Settings -> Secrets and variables -> Actions -> New secret:
   name `FIREBASE_SERVICE_ACCOUNT`, value = poori JSON file ka text.
4. Ab `main` branch par jo bhi commit/push hoga, 1-2 minute me live ho jayega (Actions tab me dikhega).

## Daily update
GitHub me file kholo -> pencil -> badlo -> Commit. Ya "Add file -> Upload files".

## Setup notes
- Firebase Auth me Google + Email/Password enable. Authorized domains me vikaatech.in jodo.
- Drive photos (optional): Cloud Console me Google Drive API + Picker API enable, OAuth consent screen me scope `drive.file`, app ko Publish karo.
- Pehla admin: `/admin.html` par login -> UID dikhega -> Firestore me collection `admins` -> Document ID = UID.
- `config/plans` aur `config/site` admin panel se bante hain (Plans / Website tab).
- Plan expiry: Admin -> Shops -> Manage.
- Backup: Firebase Console -> Firestore -> Import/Export (Blaze plan).
