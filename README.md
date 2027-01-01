# MDE Laboratory Management

The upgraded standalone application is [`MDE_Laboratory_Management_System.html`](MDE_Laboratory_Management_System.html). The original `With drive backup option` file is retained unchanged.

## Open the application

Download the HTML file and open it in a current browser. Local reports remain in that browser's local storage. Use **Data & backup** to download a JSON backup regularly.

## Configure Google Drive backup

Drive backup uses Google Identity Services and the Google Drive API; it does not rely on a desktop Drive-sync folder.

1. Merge this change to `main`. In the repository, open **Settings → Pages** and set the source to **GitHub Actions** if it is not already enabled. The included workflow then publishes the app at `https://mdalam073.github.io/Lab/`. A `file://` URL or GitHub's raw file view cannot complete Google OAuth.
2. In Google Cloud Console, create/select a project, enable the Google Drive API, and create an OAuth client ID of type **Web application**.
3. Add `https://mdalam073.github.io` to **Authorized JavaScript origins**. Configure the OAuth consent screen and add your Google account as a test user if the app remains in testing.
4. In **Data & backup**, enter the OAuth client ID ending in `.apps.googleusercontent.com`, save it, and connect Google Drive.
5. Use **Back up now** to upload a timestamped JSON backup to the visible `MDE Laboratory Backups` folder. Use **Refresh Drive backups** and **Restore selected** to restore one.

The app requests the narrow `drive.file` permission, stores the client ID locally, and keeps OAuth access tokens in memory only. Never put a client secret in the HTML. Google OAuth and Drive upload/restore require internet access and a correctly configured client ID.

## Restore behavior

Restore validates record shapes and test keys. Existing record IDs and repeated report numbers in a backup are skipped rather than causing the whole backup to be rejected or overwriting local records. The restore summary reports skipped duplicates.

## Standalone limitations

Role selection is local workflow guidance, not secure authentication. Shared concurrent data, enforceable permissions, and server-side audit history require a backend.
