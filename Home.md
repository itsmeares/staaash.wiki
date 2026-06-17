# Staaash

Staaash is an open-source, self-hosted file drive for people and groups who want to keep their files on storage they control.

It is built for ordinary file work — uploading, browsing, searching, sharing, favoriting, recovering from trash, and understanding whether the instance is healthy.

> Staaash is currently beta software. Do not keep important files in Staaash unless you also have a separate backup.

## What Staaash is for

Staaash is designed for:

- solo self-hosters
- households and families
- small trusted friend groups
- privacy-minded users who want a practical alternative to commercial cloud storage

The goal is not to become a huge collaboration platform. The goal is to make the core trust loop dependable:

install → upload → organize → share → back up → restore → upgrade → understand health

## System shape

A Staaash instance has four main parts:

- **Web app** — the signed-in file workspace, sharing, settings, and admin surface
- **Worker** — background jobs, cleanup, reconciliation, and media-related work
- **PostgreSQL** — metadata, users, sessions, files, folders, shares, jobs, and settings
- **File storage volume** — original uploaded file bytes on local disk

Logical folders live in the database. Physical file bytes live on the storage volume.

## Start here (These pages are currently being built)

- [[Installation]]
- [[Configuration]]
- [[Backup and Restore]]
- [[Updating]]
- [[Admin Guide]]
- [[User Management]]
- [[Troubleshooting]]

## Important operating notes

Back up both the file library and the database. A backup that only includes one of them is incomplete.

By default, Docker Compose uses:

- `library` for uploaded files
- `postgres` for database data

If you changed the storage paths in `.env`, back up those custom paths instead.

## Project status

Staaash is beta software moving toward a release-candidate shape. Expect the product to be usable, but treat upgrades and backups seriously.

The current focus is reliability around:

- file upload, download, move, rename, trash, restore, and delete
- sharing files and folders
- admin health visibility
- worker jobs
- backup and restore confidence
- upgrade safety
- clear user management

## Non-goals for now

Staaash is being built slowly, these features are not in the current direction **HOWEVER they can still get into direction in the future**. The current direction does not include:

- desktop sync clients
- native mobile apps
- S3-compatible storage backends
- complex team collaboration permissions
- a microservice split

## Acknowledgements

Staaash was inspired in part by Immich and by the care its maintainers and community put into self-hosted software.

Staaash is an independent project, but it exists partly because **Immich made this kind of work feel possible**.

## Repository

Main project repository:

https://github.com/itsmeares/staaash