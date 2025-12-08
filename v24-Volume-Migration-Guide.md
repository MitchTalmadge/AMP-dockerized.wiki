# Summary
Due to a high risk of data loss for certain game servers (ASKA, Saleblazers, Satisfactory, and Sunkenland at the time of writing), it is now recommended to mount `/home/amp` instead of `/home/amp/.ampdata`, so that directories such as `/home/amp/.config` are also persisted.

Before v24, we recommended mounting `/home/amp/.ampdata`, which has traditionally served as the root for all AMP data (hence the name). However, some games have started to store save data in unexpected places, such as `/home/amp/.config`. This puts them into ephemeral (temporary) storage which is **deleted** when the container is removed (such as during an update to the container through Unraid). There is no way to recover this data once the container is removed. To preserve the data so your games are not lost, this guide has been created.

> [!TIP]
> Even if you do not host these games, I still would recommend doing the migration.

# How to Migrate
Don't be frightened, it's actually pretty easy! We are going to do four simple things, in this order: 
1. Make Backups
2. Update the Image
3. Update the Volume
4. Restore Backups

> [!TIP]
> It is best to read all the instructions first to understand the process before actually following them.

> [!WARNING] 
> - Don't press update yet! The backups must be completed first. If at any time you have questions or need help, please [post in the discussion](https://github.com/MitchTalmadge/AMP-dockerized/discussions/247).
> - Don't skip ahead. Don't try changing the mount point before updating the image. Follow the steps as I have written them and you will be fine!
>     - v23 is built to mount `/home/amp/.ampdata` and will not persist `.ampdata` if `/home/amp` is mounted instead. This is why you must follow this guide in the order the steps are defined (backup, then update, then change mount point, then restore).

> [!NOTE]
> If you have already updated the image:
> - I still recommend following the guide.
> - If you were not running one of the listed games (ASKA, Saleblazers, Satisfactory, or Sunkenland), your save data should be fine. You may need to click "update" inside your game instances to re-install any missing server files.
> - If you _were_ running one of those games, and you don't see your game saves anymore, I am sorry 💔 The data is gone if you do not have a backup.

## Step 1: Make Backups
**Repeat these steps for each game server.**

1. Log into AMP
2. Go to your game instance
3. Stop the game server (The backup will fail without any error messages if the game is left running)
4. Go to the Backups tab
5. Create a manual backup
6. Wait for completion
7. Double-check that the backup completed by refreshing the Backups tab; it should show the backup listed at the top

Once finished, a copy of your save data is safely backed up to the correct part of the container that persists between updates. 

> [!TIP]
> Although the data should be safe now, I would still recommend downloading the data to another location, such as Google Drive; frankly it's just good practice:   
> 1. Go to the File Manager tab
> 2. Click on `LocalBackups`
> 3. Right-click and Download each file in that folder (including `Backups.json`)
> 4. Put the files somewhere safe :)

## Step 2: Update the Image
1. Stop the container. If using Docker Compose, bring it `down` as well.
2. Click update / pull the new image (`mitchtalmadge/amp-dockerized:latest` or `mitchtalmadge/amp-dockerized:v24`)
3. Start the container once and then stop it once it is fully booted. Make sure the logs say (near the beginning):

```
Checking data volume...
Data volume is ok!
```

If not, please [post in the discussion](https://github.com/MitchTalmadge/AMP-dockerized/discussions/247).

## Step 3: Update the Volume
All you have to do is change the mount point inside the container. The host mount does not need to be changed. The V24 image will detect the change and re-arrange files as needed.

1. Stop the container if it's running
2. Update the volume in the docker configuration:
    - For Unraid users:
        1. Edit the volume variable: 
        <img width="737" alt="image" src="https://github.com/user-attachments/assets/2e27ac57-1c8f-433c-8ad9-d4bd1d4098fe" />
        
        2. Remove `.ampdata` from the `Container Path`. Don't change the Host Path:
        <img width="992" alt="image" src="https://github.com/user-attachments/assets/fc17d5de-891d-4fad-8c69-e9c8aa249aba" />

        3. Save and apply the changes
    - For `docker compose` & `docker run`: Change the volume from e.g. `somedir:/home/amp/.ampdata` to `somedir:/home/amp/`
3. Start the container. In the startup logs, you should see these messages: 
```
Checking data volume...
Updated data volume detected. Migration is required.
Beginning data migration...
Migration complete.
Data volume is ok!
```

If not, please [post in the discussion](https://github.com/MitchTalmadge/AMP-dockerized/discussions/247).

## Step 4: Restore Backups
**Repeat these steps for each game server.**

1. Log into AMP
2. Go to your game instance
3. Stop the game server
4. Go to the Backups tab
5. Click on the backup you made
6. Click "Restore Backup" and confirm the decision
7. Wait for completion
8. Connection may be lost; if so, wait for it to reconnect, and if it takes more than a few minutes, try refreshing
9. Start the game server. Sometimes it may re-install packages, but this is normal. The game saves will still be there

## Step 5: Verify
Log into your games and make sure your data is still there. If it's all good, you're done! I’d love if you’d let me know that it went okay in [this discussion](https://github.com/MitchTalmadge/AMP-dockerized/discussions/258#discussioncomment-15188571) :)

Thank you for following these steps and dealing with this complication. I don't expect this to ever happen again.