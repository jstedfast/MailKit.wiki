# ImapFolder.CreateStream Method 
 

Create a backing stream for use with the GetMessage, GetBodyPart, and GetStream methods.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected virtual Stream CreateStream(
	Nullable<UniqueId> uid,
	string section,
	int offset,
	int length
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The unique identifier of the message, if available.</dd><dt>section</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The section of the message that is being fetched.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting offset of the message section being fetched.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the stream being fetched, measured in bytes.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />The stream.

## Remarks

Allows subclass implementations to override the type of stream created for use with the GetMessage, GetBodyPart and GetStream methods.

This could be useful for subclass implementations that intend to implement support for caching and/or for subclass implementations that want to use temporary file streams instead of memory-based streams for larger amounts of message data.

Subclasses that implement caching using this API should wait for <a href="M_MailKit_Net_Imap_ImapFolder_CommitStream">CommitStream(Stream, UniqueId)</a> before adding the stream to their cache.

Streams returned by this method SHOULD clean up any allocated resources such as deleting temporary files from the file system.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>The *uid* will not be available for the various GetMessage(), GetBodyPart() and GetStream() methods that take a message index rather than a <a href="T_MailKit_UniqueId">UniqueId</a>. It may also not be available if the IMAP server response does not specify the `UID` value prior to sending the `literal-string` token containing the message stream.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br /><a href="M_MailKit_Net_Imap_ImapFolder_CommitStream">ImapFolder.CommitStream(Stream, UniqueId)</a><br />