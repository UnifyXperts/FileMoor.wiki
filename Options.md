Set the options in the setup steps, or with **All Settings** on the card of a storage.

| Option | What it does |
| --- | --- |
| Folders | New files in these folders go to the storage. Home also takes the files of each folder that has no storage. |
| Ignored DocTypes | Files attached to these DocTypes stay on the server. |
| Bucket Folder | Puts new files in a folder of the bucket. |
| Open Files With Temporary Bucket Links | The browser gets the file from the bucket with a link that expires. Anyone who has the link can open the file until then. |
| Public Base URL | Public files link straight to the bucket or a CDN. |
| Check This Storage Every Day | Tells every System Manager when the check fails. |
| Back Up This Site | Puts a daily or weekly backup in the bucket, and keeps the number of backups that you set. |
| Archive Files After (Days) | Moves older files to another storage each day. |
| Upload Large Files Straight to the Bucket | Adds **Large File** to the upload dialog, for files of up to 5000 MB. The bucket needs the CORS rule that the setup shows. |

A backup holds the database and the site config with its encryption key. Keep the bucket private.
