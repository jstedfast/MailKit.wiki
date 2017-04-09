# ImapFolder.CommitStream Method 
 

Commit a stream returned by <a href="M_MailKit_Net_Imap_ImapFolder_CreateStream">CreateStream(Nullable(UniqueId), String, Int32, Int32)</a>.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected virtual Stream CommitStream(
	Stream stream,
	UniqueId uid
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The stream.</dd><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique identifier of the message.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />The stream.

## Remarks

Commits a stream returned by <a href="M_MailKit_Net_Imap_ImapFolder_CreateStream">CreateStream(Nullable(UniqueId), String, Int32, Int32)</a>.

This method is called only after both the message data has successfully been written to the stream returned by <a href="M_MailKit_Net_Imap_ImapFolder_CreateStream">CreateStream(Nullable(UniqueId), String, Int32, Int32)</a> and a <a href="T_MailKit_UniqueId">UniqueId</a> has been obtained for the associated message.

For subclasses implementing caching, this method should be used for committing the stream to their cache.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Subclass implementations may take advantage of the fact that CommitStream(Stream, UniqueId) allows returning a new <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> reference if they move a file on the file system and wish to return a new <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> based on the new path, for example.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br /><a href="M_MailKit_Net_Imap_ImapFolder_CreateStream">ImapFolder.CreateStream(Nullable(UniqueId), String, Int32, Int32)</a><br />