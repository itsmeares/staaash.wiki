# Installation

This page sets up Staaash on one computer with Docker. It takes about ten minutes.

## What you need

- A Linux computer or server (Intel/AMD or ARM), or a Windows computer with Docker Desktop.
- Docker with the Compose plugin. To check, run `docker compose version`. If you see a version number, you are ready.
- A disk with room for your files.

## Step 1. Download two files

1. Open the [releases page](https://github.com/itsmeares/staaash/releases).
2. Pick the newest release. Releases marked "Pre-release" are release candidates. They are for people who want to test the next version.
3. Under **Assets**, download `docker-compose.yml` and `example.env`.
4. Put both in a new, empty folder, for example `staaash`.

## Step 2. Make your settings file

1. Rename `example.env` to `.env`.
2. Open `.env` in a text editor.
3. Set `DB_PASSWORD` to a long password. Use only letters and numbers. Symbols and spaces break the database connection.

You can leave everything else alone. Every setting is explained in [[Configuration]].

## Step 3. Start it

In the folder with your two files, run:

```console
docker compose up -d
```

The first start downloads the images. This can take a few minutes. Check that all three parts are running:

```console
docker compose ps
```

You should see `staaash_server`, `staaash_worker` and `staaash_postgres`, all running.

## Step 4. Create your account

Open `http://localhost:2113` in a browser. On another computer, use the server's address instead, for example `http://192.168.1.20:2113`.

The first account you create becomes the **owner**. The owner is also an admin. Pick a strong password, and keep it somewhere safe.

## Where your data lives

Next to your `docker-compose.yml`, Staaash creates two folders:

- `library` holds your uploaded files.
- `postgres` holds the database.

Never edit or move files inside these folders by hand. Staaash tracks every change, and a hand edit can leave it confused. To change where they live, set `UPLOAD_LOCATION` and `DB_DATA_LOCATION` in `.env` before the first start. See [[Configuration]].

## What next

- Do your first backup now: [[Backup and Restore]].
- Put it behind a domain name with HTTPS: [[Reverse Proxy]].
- Invite family or friends: [[User Management]].
- If it does not start: [[Troubleshooting]].
