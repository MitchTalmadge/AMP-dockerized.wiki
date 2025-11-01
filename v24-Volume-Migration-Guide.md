> [!WARNING]
> You are reading this before V24 has been released. Thank you for reading ahead, but you **must not perform the migration steps until V24 is released.**

# Summary
Due to a high risk of data loss for certain game servers (ASKA, Saleblazers, Satisfactory, and Sunkenland at the time of writing), it is now recommended to mount `/home/amp` instead of `/home/amp/.ampdata`, so that directories such as `/home/amp/.config` are also persisted.

# How Data Loss Occurs
The container is configured by default to only map the volume `/home/amp/.ampdata`, which has traditionally served as the root for all AMP data (hence the name). However, some games have started to store save data in unexpected places, such as `/home/amp/.config`. This puts them into ephemeral storage which is **deleted** when the container is removed (such as during an update to the container through Unraid). There is no way to recover this data once the container is removed.

# Immediate Action Required
**BEFORE UPDATING**, follow the steps below to back up your game data and change volumes. If at any time you have questions or need help, please [post in the discussion](https://github.com/MitchTalmadge/AMP-dockerized/discussions/247).

If you have already started the update in Unraid: I'm sorry; unfortunately there is no way to recover the data because of how eagerly Unraid deletes the old container. I dearly hope that you have  been making backups. If you do have backups, you can skip to the migration section below. Losing game data **sucks** and I know the pain well.

## Step 1: Make a Backup
**Repeat these steps for each game server.**

1. Log into AMP
2. Go to your game instance
3. Stop the game server (the backup will fail without any error messages if the game is still running)
4. Go to the Backups tab
5. Create a manual backup.
6. Wait for completion.
7. Double-check that the backup completed by refreshing the Backups tab; it should show the backup listed at the top.

Once finished, a copy of your save data is safely backed up to the correct part of the container that persists between updates. 

That said, I would recommend downloading the data to another location for redundancy:   

1. Go to the File Manager tab
2. Click on `LocalBackups`
3. Right-click and Download each file in that folder (including `Backups.json`).
4. Upload the files to Google Drive or wherever else is safe to you.

## Step 2: Migration
V24 is intelligent enough to detect the volume change and will remap files as necessary.

1. Pull/download/install the new update. **You must do this before moving on.** 
    - On Unraid, go to the Docker tab and check for updates, then click "apply update" on AMP.
    - For `docker compose`, you can do `docker compose down && docker compose pull`.
2. Stop the container if it's running.
3. Update the volume in the docker configuration:
    - For Unraid users:
        1. Edit the volume variable: 
        <img width="737" height="210" alt="image" src="https://github.com/user-attachments/assets/2e27ac57-1c8f-433c-8ad9-d4bd1d4098fe" />
        
        2. Remove `.ampdata` from the `Container Path`. Don't change the Host Path:
        <img width="992" height="328" alt="image" src="https://github.com/user-attachments/assets/fc17d5de-891d-4fad-8c69-e9c8aa249aba" />

        3. Save and apply the changes.
    - For `docker compose` & `docker run`: Change the volume from e.g. `./ampdata:/home/amp/.ampdata` to `./ampdata:/home/amp/`
4. Start the container. In the startup logs, you should see these messages: 
```
Checking volume structure...
Updated volume mount detected. Migrating .ampdata...
Migration complete.
```

## Step 3: Restore Data
**Repeat these steps for each game server.**

1. Log into AMP
2. Go to your game instance
3. Stop the game server
4. Go to the Backups tab
5. Click on the backup you made.
6. Click "Restore Backup" and confirm the decision.
7. Wait for completion.
8. Connection may be lost; if so, wait for it to reconnect, and if it takes more than a few minutes, try refreshing.
9. Start the game server. Sometimes it may re-install packages, but this is normal. The game saves will still be there.

## Step 4: Verify
Log into your games and make sure your data is still there. If it's all good, you're done!