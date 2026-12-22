A storage is one bucket, with the key that opens it. A site can have more than one.

Open **FileMoor** in the desk and click **Set Up a Storage**. If the site has a storage already, click **Add Storage**.

![Step 1, the provider](images/setup-provider.png)

| Step | What you do |
| --- | --- |
| Provider | Choose Amazon S3, Cloudflare R2, MinIO, or Other for a service that works like S3. |
| Bucket | Create the bucket with the steps on the page. Then enter its name and its region or endpoint. |
| Access | Create an access key with the policy on the page, and paste the key. |
| Files | Choose all new files, only some folders, or only files that you pick. |
| Links | Choose how people open the files. Through this site is the safe choice to start with. |
| Automation | Turn on the daily check, backups, the archive or large uploads. All are optional. |
| Review | Click **Check and Finish**. |

![Step 2, the bucket, with the steps for Amazon S3](images/setup-bucket.png)

![Step 7, the review](images/setup-saved.png)

The check finds the bucket, uploads a test file, reads it, makes sure that a stranger cannot open private files, and deletes the test file. The storage turns on only when the check passes.

To change a storage later, click **Configure** on its card.

## Keep the bucket private

The bucket may give out its `public` folder, and nothing else. Cloudflare R2 makes a whole bucket public, so keep public access off there.
