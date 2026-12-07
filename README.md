# Finance

A personal finance dashboard for tracking transactions, projects, invoices, savings goals, investments, events, and work time.

## Run locally

Open `index.html` in a browser. Finance starts empty and saves entries in that browser. Use Settings to export or restore a JSON backup. Keep your exports and sync files outside the repository. Charts and fonts load from public CDNs.

## Publish on GitHub Pages

Extract the ZIP and commit its contents to the root of your repository. In the repository’s Pages settings, publish from the branch containing `index.html` and select the root folder. The site runs as static HTML and requires no build step.

## Optional cloud sync

Browser storage works without an account. To sync across devices with your own Firebase project, enable Email/Password authentication, add your hosting domain to the authorized domains, and create a Firestore database. Apply the included `firestore.rules` to your database. Create an Authentication user and a Firestore document at `owners/USER_UID` with a Boolean field `enabled` set to true.

Replace `const FIREBASE_CONFIG = null` in `index.html` with the web app configuration from your own Firebase project, then publish the updated HTML. Use only the client web configuration here. Keep service account keys and account passwords private. The hosted app will then require sign-in. To move local records into your account, export a backup in local mode and restore it after signing in.
