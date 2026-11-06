# Backup and Restore

Staaash is not a backup system. It is a drive. If the disk dies, or you delete the wrong folder, your files are gone unless you have a backup.

## What to back up

Two folders, always together:

- `library` holds your uploaded files.
- `postgres` holds the database. It remembers file names, folders, people and share links.

A backup with only one of them is not complete. Files without the database lose their names and folders. A database without the files has names that point to nothing.

These are the default names. If you changed `UPLOAD_LOCATION` or `DB_DATA_LOCATION` in your `.env` file, back up those folders instead.

Preview pictures and zip files do not need special care. Staaash can rebuild them. Your original files cannot be rebuilt.

## Make a backup

Stop everything first, so no file changes while you copy.

1. Stop the web app:

   ```console
   docker compose stop staaash
   ```

2. Give the worker a minute to finish its work. In the admin **Storage** screen, **Unfinished changes** should say "Nothing unfinished". If it shows something marked as needing recovery, stop here and read [[Troubleshooting]]. Do not back up yet.

3. Stop the worker, then the database:

   ```console
   docker compose stop worker
   docker compose stop db
   ```

4. Check that nothing is running:

   ```console
   docker compose ps --status running
   ```

   The list must be empty. Do not copy the database folder while the database runs. The copy would be broken.

5. Copy both folders (`library` and `postgres`) to your backup place. Copy them in the same session, so they match.

6. Start Staaash again:

   ```console
   docker compose up -d db staaash worker
   ```

Keep more than one copy. A good start is one copy on another disk in the same house, and one copy somewhere else, such as a different building or an online storage service you trust.

## Practice a restore

A backup you never tried is only a hope. Practice on a spare computer or a new folder, never over your real install.

1. Make a new empty folder with a `docker-compose.yml` and a `.env` file from your real install.
2. Do not start anything yet. Run `docker compose ps --status running` and check that it is empty.
3. Put your backed-up folders where `UPLOAD_LOCATION` and `DB_DATA_LOCATION` point. With the defaults, that is `./library` and `./postgres`.
4. Start it:

   ```console
   docker compose up -d db staaash worker
   ```

5. Sign in as the owner.
6. Open the admin **Jobs** screen and run **Restore check**. It compares the files on disk with what the database remembers.
7. Try the basics:
   - upload a small file
   - download an old file
   - open a folder
   - search for a file
   - restore something from trash
   - open a share link, if you use shares

If something fails, keep the restored copy as it is and do not use it as your main copy. Ask for help in [GitHub Discussions](https://github.com/itsmeares/staaash/discussions).

## When you really restore

Do the same steps on the real computer, with the Staaash services stopped and the two folders replaced from your backup. Then run **Restore check** in **Jobs**.

For the full technical version, see [backup-restore.md](https://github.com/itsmeares/staaash/blob/main/docs/operations/backup-restore.md) in the project.
