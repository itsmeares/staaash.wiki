# Staaash

Staaash is a free, open-source drive you run on your own computer. You keep your files on a disk you control. You can upload, browse, search, share and restore files from a web page or the desktop app.

> Staaash is in release candidate testing. Keep a separate backup of anything you cannot lose.

## Who it is for

- people who host things at home
- families and households
- small groups of friends who trust each other
- anyone who wants a private alternative to a big cloud service

Staaash is a drive for one person or a small group. It is not a team collaboration suite.

## How it works

One Staaash install has four parts:

- **Web app.** The pages you click on. It also holds sharing, settings and the admin area.
- **Worker.** A helper that works in the background. It makes previews, cleans up and checks files.
- **PostgreSQL.** The database. It remembers names, folders, people and share links.
- **Storage volume.** A folder on your disk that holds the real bytes of your files.

## Start here

1. [[Installation]]: set Staaash up with Docker.
2. [[Configuration]]: change the settings in the `.env` file.
3. [[Backup and Restore]]: protect your files, and practice getting them back.
4. [[Updating]]: move to a newer version safely.
5. [[Troubleshooting]]: fix common problems.

## Using Staaash

- [[Sharing Files]]: send a link to a file or folder, and turn it off later.
- [[Desktop App]]: keep a folder on your computer in sync with your drive.
- [[Reverse Proxy]]: reach Staaash at a name like `drive.example.com` with HTTPS.

## Running it for other people

- [[Admin Guide]]: the Overview, Users, Storage, Jobs and Settings screens.
- [[User Management]]: invite people, set storage limits and reset passwords.

## Back up two things

Back up the file folder and the database folder together. A backup with only one of them is not complete. With the default setup these folders are `library` (files) and `postgres` (database). Read [[Backup and Restore]] before you rely on Staaash.

## Need help

- Ask a question or share an idea in [GitHub Discussions](https://github.com/itsmeares/staaash/discussions).
- Report a bug in the [issue tracker](https://github.com/itsmeares/staaash/issues).
- Report a security problem privately. Read the [security policy](https://github.com/itsmeares/staaash/blob/main/.github/SECURITY.md).

## Thanks

Staaash was inspired by Immich, and by the care its maintainers and community put into self-hosted software. Staaash is an independent project, but it exists partly because Immich made this kind of work feel possible.

## Code

The project lives at https://github.com/itsmeares/staaash.
