# ImapClient.CreateImapFolder Method 
 

Instantiate a new <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a>.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected virtual ImapFolder CreateImapFolder(
	ImapFolderConstructorArgs args
)
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="T_MailKit_Net_Imap_ImapFolderConstructorArgs">MailKit.Net.Imap.ImapFolderConstructorArgs</a><br />The constructior arguments.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a><br />The IMAP folder instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*args* is `null`.</td></tr></table>

## Remarks

Creates a new <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a> instance.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This method's purpose is to allow subclassing <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />