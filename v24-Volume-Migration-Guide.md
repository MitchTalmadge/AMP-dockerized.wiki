> [!WARNING]
> You are reading this before [V24 has been released](https://github.com/MitchTalmadge/AMP-dockerized/releases/tag/v24). Thank you for reading ahead, but you **must not perform the migration steps until V24 is published.**

# Summary
Due to a high risk of data loss for certain game servers (ASKA, Saleblazers, Satisfactory, and Sunkenland at the time of writing), it is now recommended to mount `/home/amp` instead of `/home/amp/.ampdata`, so that directories such as `/home/amp/.config` are also persisted.

# How Data Loss Occurs
The container is configured by default to only map the volume `/home/amp/.ampdata`, which has traditionally served as the root for all AMP data (hence the name). However, some games have started to store save data in odd places, such as `/home/amp/.config`. This puts them into ephemeral storage which is **deleted** when the container is removed (such as during an update to the container through Unraid). There is no way to recover this data except by digital forensics, and even then it's highly unlikely.

# Immediate Action Required
**BEFORE UPDATING**, follow the steps below to back up your game data and change volumes.

If you have already started the update in Unraid: I'm sorry; unfortunately there is no way to recover the data because of how eagerly Unraid deletes the old container. I dearly hope that you have  been making backups. If you do have backups, you can skip to the migration section below. Losing game data **sucks** and I know the pain well.

## Make a Backup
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

## Mitigation

 
## How to Restore
Ideally, this will not be needed. However, if you do experience data loss, follow these steps:

1. Log into AMP
2. Go to your game instance
3. Stop the game server
4. Go to the Backups tab
5. Click on the backup you made.
6. Click "Restore Backup" and confirm the decision.
7. Wait for completion.
8. Connection may be lost; wait for it to reconnect. If it takes more than a few minutes, try refreshing.