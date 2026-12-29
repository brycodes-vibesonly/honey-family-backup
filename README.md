# Honey Family Backup

This repository publishes the static information pages used by the household backup app’s Google consent screen. The scheduled job runs on the household server. Backed-up data lives in the owner’s Google Drive.

| File | Published page |
|---|---|
| `index.html` | [Application homepage](https://brycodes-vibesonly.github.io/honey-family-backup/) |
| `privacy.html` | [Privacy policy](https://brycodes-vibesonly.github.io/honey-family-backup/privacy.html) |

## Maintaining the site from a new computer

1. Sign in to GitHub using an account authorized to maintain this repository. Read both HTML files and review the current privacy and permission descriptions before editing.
2. Keep both public URLs stable. Make the smallest text change needed on a branch and review the diff. Publish through the existing GitHub Pages configuration. No build tool or application credentials are needed to edit the static pages.
3. From a signed-out browser, open the homepage, follow its privacy link and return using the homepage link. Confirm the public text accurately describes the deployed app and its actual data use.
4. If the repository moves or the Pages URL changes, the authorized Google Cloud administrator must reconcile both URLs and the authorized domain with the existing consent configuration. Record the result in the private operations handoff.
5. If a site edit breaks a page, revert the specific change and check both published URLs again.

## Operator handoff

The designated family administrator holds the private server, access-recovery and file-restore instructions. Repository access to these public pages is independent of access to household backups. Use this repository for public explanatory text only. Keep operational records, account details, file inventories, device addresses, client credentials, tokens and backup contents in approved private storage.
