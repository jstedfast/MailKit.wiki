# ImapFolder Constructor 
 

Initializes a new instance of the <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public ImapFolder(
	ImapFolderConstructorArgs args
)
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="T_MailKit_Net_Imap_ImapFolderConstructorArgs">MailKit.Net.Imap.ImapFolderConstructorArgs</a><br />The constructor arguments.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*args* is `null`.</td></tr></table>

## Remarks

Creates a new <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a>.

If you subclass <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a>, you will also need to subclass <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> and override the <a href="M_MailKit_Net_Imap_ImapClient_CreateImapFolder">CreateImapFolder(ImapFolderConstructorArgs)</a> method in order to return a new instance of your ImapFolder subclass.


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />