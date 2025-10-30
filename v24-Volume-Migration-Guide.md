> [!WARNING]
> You are reading this before V24 has been released. Thank you for reading ahead, but you **must not perform the migration steps until V24 is released.**

# Summary
Due to a high risk of data loss for certain game servers (ASKA, Saleblazers, Satisfactory, and Sunkenland at the time of writing), it is now recommended to mount `/home/amp` instead of `/home/amp/.ampdata`, so that directories such as `/home/amp/.config` are also persisted.

# How Data Loss Occurs
The container is configured by default to only map the volume `/home/amp/.ampdata`, which has traditionally served as the root for all AMP data (hence the name). However, some games have started to store save data in odd places, such as `/home/amp/.config`. This puts them into ephemeral storage which is **deleted** when the container is removed (such as during an update to the container through Unraid). There is no way to recover this data except by digital forensics, and even then it's highly unlikely.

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
The goal of this step is to move your volume data so that the new volume can access it properly.

1. Pull/download/install the new update. **DO THIS FIRST.** (On Unraid, click "apply update". On other systems, you can do `docker compose down && docker compose pull` or similar).
2. Stop the container if it's running.
3. Rename your current volume to `.ampdata` (**MUST be called `.ampdata`**), and put it into a new directory. This new directory will become the `/home/amp` volume.
    For example, assuming that your volume is at `/mnt/user/appdata/amp`, you should move it to `/mnt/user/appdata/amp/.ampdata`. Here is how you would accomplish that:
    1. Rename the old directory to `.ampdata`: 
        ```
        mv /mnt/user/appdata/amp /mnt/user/appdata/.ampdata
        ```
    2. Optionally (though recommended), you can back up your `.ampdata` now:
        ```
        cp -a /mnt/user/appdata/.ampdata /mnt/user/appdata/.ampdata.bak
        ```
    2. Create a new directory in place of the original. This will be mapped to `/home/amp`:
        ```
        mkdir /mnt/user/appdata/amp
        ```
    3. Move the old data into the new directory, like so:
        ```
        mv /mnt/user/appdata/.ampdata /mnt/user/appdata/amp/
        ```
    4. At this point, the data that was at `/mnt/user/appdata/amp` is now at `/mnt/user/appdata/amp/.ampdata`.

If you prefer, here is a copy-pasteable script to complete this automatically from the terminal. Adjust the path according to your system.
```
VOLUME_PATH="/mnt/user/appdata/amp"
mv "${VOLUME_PATH}" "${VOLUME_PATH}_old" && \
mkdir -p "${VOLUME_PATH}" && \
mv "${VOLUME_PATH}_old" "${VOLUME_PATH}/.ampdata" && \
cp -a "${VOLUME_PATH}/.ampdata" "${VOLUME_PATH}/.ampdata.bak"
```

4. Update the volume in the docker configuration:
    - For Unraid users:
        1. Edit the volume variable: 
        <img width="737" height="210" alt="image" src="https://github.com/user-attachments/assets/2e27ac57-1c8f-433c-8ad9-d4bd1d4098fe" />
        
        2. Remove `.ampdata` from the `Container Path`. If you followed my example above, you will not need to change `Host Path`:
        <img width="992" height="328" alt="image" src="https://github.com/user-attachments/assets/fc17d5de-891d-4fad-8c69-e9c8aa249aba" />

        3. Save and apply the changes.
    - For other users:
        1. Edit the volume mapping in your docker compose file or your `docker run` command accordingly. 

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