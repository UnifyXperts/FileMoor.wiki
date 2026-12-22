Click **Check** on the card of the storage first. It names the step that fails and the reason.

| Problem | What to do |
| --- | --- |
| The provider does not know this Access Key | Copy the key again. A new key can need a minute to work. |
| The Secret Key does not match the Access Key | Copy the secret again, or make a new key. |
| The key is valid but has no permission | Compare the policy of the key with the one in the setup. Check the bucket name in it. |
| The bucket is in another region | Copy the region from the bucket list of your provider. |
| No answer | Check the address, the HTTPS setting and the firewall of the server. |
| A new file stays on the server | The bucket did not answer during the upload. The file is safe. Read the Error Log, then move the file. |
| A large upload fails in the browser | Add the CORS rule to the bucket. |
| Storage Disabled | Click **Turn On** on the card. Until then, people can open the files but not add, move or delete them. |
| The uninstall stops | Move all files to **This server**. |

To report a problem, open a [GitHub issue](https://github.com/UnifyXperts/FileMoor/issues). Do not paste keys or temporary links.
