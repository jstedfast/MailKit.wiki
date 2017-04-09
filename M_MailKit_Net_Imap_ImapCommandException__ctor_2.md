# ImapCommandException Constructor (ImapCommandResponse, String, String, Exception)
 

Initializes a new instance of the <a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public ImapCommandException(
	ImapCommandResponse response,
	string responseText,
	string message,
	Exception innerException
)
```


#### Parameters
&nbsp;<dl><dt>response</dt><dd>Type: <a href="T_MailKit_Net_Imap_ImapCommandResponse">MailKit.Net.Imap.ImapCommandResponse</a><br />The IMAP command response.</dd><dt>responseText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The human-readable response text.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message.</dd><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The inner exception.</dd></dl>

## Remarks
Creates a new <a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a>.

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapCommandException__ctor">ImapCommandException Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />