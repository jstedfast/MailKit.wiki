# ImapClient.AppendLimit Property 
 

Gets the maximum size of a message that can be appended to a folder.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Nullable<uint> AppendLimit { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>)<br />The append limit.

## Remarks

Gets the maximum size of a message, in bytes, that can be appended to a folder.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>If the value is not set, then the limit is unspecified.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />