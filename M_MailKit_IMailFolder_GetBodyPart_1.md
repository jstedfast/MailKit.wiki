# IMailFolder.GetBodyPart Method (UniqueId, BodyPart, CancellationToken, ITransferProgress)
 

Get the specified body part.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
MimeEntity GetBodyPart(
	UniqueId uid,
	BodyPart part,
	CancellationToken cancellationToken = null,
	ITransferProgress progress = null
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The UID of the message.</dd><dt>part</dt><dd>Type: <a href="T_MailKit_BodyPart">MailKit.BodyPart</a><br />The body part.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd><dt>progress (Optional)</dt><dd>Type: <a href="T_MailKit_ITransferProgress">MailKit.ITransferProgress</a><br />The progress reporting mechanism.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The body part.

## Remarks
Gets the specified body part.

## Examples

**C#**<br />
``` C#
public static void DownloadBodyParts ()
{
    using (var client = new ImapClient ()) {
        client.Connect ("imap.gmail.com", 993, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Inbox.Open (FolderAccess.ReadOnly);

        // search for messages where the Subject header contains either "MimeKit" or "MailKit"
        var query = SearchQuery.SubjectContains ("MimeKit").Or (SearchQuery.SubjectContains ("MailKit"));
        var uids = client.Inbox.Search (query);

        // fetch summary information for the search results (we will want the UID and the BODYSTRUCTURE
        // of each message so that we can extract the text body and the attachments)
        var items = client.Inbox.Fetch (uids, MessageSummaryItems.UniqueId | MessageSummaryItems.BodyStructure);

        foreach (var item in items) {
            // determine a directory to save stuff in
            var directory = Path.Combine (baseDirectory, item.UniqueId.ToString ());

            // create the directory
            Directory.CreateDirectory (directory);

            // IMessageSummary.TextBody is a convenience property that finds the 'text/plain' body part for us
            var bodyPart = item.TextBody;

            // download the 'text/plain' body part
            var body = (TextPart) client.Inbox.GetBodyPart (item.UniqueId, bodyPart);

            // TextPart.Text is a convenience property that decodes the content and converts the result to
            // a string for us
            var text = body.Text;

            File.WriteAllText (Path.Combine (directory, "body.txt"), text);

            // now iterate over all of the attachments and save them to disk
            foreach (var attachment in item.Attachments) {
                // download the attachment just like we did with the body
                var entity = client.Inbox.GetBodyPart (item.UniqueId, attachment);

                // attachments can be either message/rfc822 parts or regular MIME parts
                if (entity is MessagePart) {
                    var rfc822 = (MessagePart) entity;

                    var path = Path.Combine (directory, attachment.PartSpecifier + ".eml");

                    rfc822.Message.WriteTo (path);
                } else {
                    var part = (MimePart) entity;

                    // note: it's possible for this to be null, but most will specify a filename
                    var fileName = part.FileName;

                    var path = Path.Combine (directory, fileName);

                    // decode and save the content to a file
                    using (var stream = File.Create (path))
                        part.ContentObject.DecodeTo (stream);
                }
            }
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_GetBodyPart">GetBodyPart Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />