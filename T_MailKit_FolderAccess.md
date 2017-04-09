# FolderAccess Enumeration
 

A folder access mode.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public enum FolderAccess
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.FolderAccess.None">**None**</td><td>0</td><td>The folder is not open.</td></tr><tr><td /><td target="F:MailKit.FolderAccess.ReadOnly">**ReadOnly**</td><td>1</td><td>The folder is read-only.</td></tr><tr><td /><td target="F:MailKit.FolderAccess.ReadWrite">**ReadWrite**</td><td>2</td><td>The folder is read/write.</td></tr></table>

## Remarks
A folder access mode.

## Examples

**C#**<br />
``` C#
public static void DownloadMessages ()
{
    using (var client = new ImapClient ()) {
        client.Connect ("imap.gmail.com", 993, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Inbox.Open (FolderAccess.ReadOnly);

        var uids = client.Inbox.Search (SearchQuery.All);

        foreach (var uid in uids) {
            var message = client.Inbox.GetMessage (uid);

            // write the message to a file
            message.WriteTo (string.Format ("{0}.eml", uid));
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />