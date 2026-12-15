# HK Ops & Costing Manager

A standalone browser application for housekeeping operations, inventory, agency costing, fleet maintenance and reporting.

## Deploy with GitHub Pages

1. Create a new GitHub repository named `hk-ops-costing`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

Expected URL (if the repository owner is `sajidkzm`):
`https://sajidkzm.github.io/hk-ops-costing/`

## Cloud sync

The app includes an optional Firebase Firestore cloud-sync setup screen. The source currently has `CUSTOM_CLOUD_CONFIG = null`, so a new deployment starts in local-browser mode until a Firebase Web App configuration is supplied in the app's **Cloud Sync Setup** screen.

For multi-device/team sync, configure Firebase Authentication (Anonymous sign-in) and Firestore, then configure appropriate production Firestore security rules before entering real operational data. Do not use open/test-mode Firestore rules for sensitive or business data.

## Notes

- The original application source has been preserved as `index.html`.
- The page loads Tailwind CSS, Chart.js, SheetJS, Font Awesome, Google Fonts and Firebase modules from public CDNs.
- GitHub Pages hosts the frontend only; it does not provide a database or authentication backend.