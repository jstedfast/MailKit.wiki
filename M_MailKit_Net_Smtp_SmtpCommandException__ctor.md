# SmtpCommandException Constructor (SmtpErrorCode, SmtpStatusCode, MailboxAddress, String)
 

Initializes a new instance of the <a href="T_MailKit_Net_Smtp_SmtpCommandException">SmtpCommandException</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public SmtpCommandException(
	SmtpErrorCode code,
	SmtpStatusCode status,
	MailboxAddress mailbox,
	string message
)
```


#### Parameters
&nbsp;<dl><dt>code</dt><dd>Type: <a href="T_MailKit_Net_Smtp_SmtpErrorCode">MailKit.Net.Smtp.SmtpErrorCode</a><br />The error code.</dd><dt>status</dt><dd>Type: <a href="T_MailKit_Net_Smtp_SmtpStatusCode">MailKit.Net.Smtp.SmtpStatusCode</a><br />The status code.</dd><dt>mailbox</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The rejected mailbox.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message.</dd></dl>

## Remarks
Creates a new <a href="T_MailKit_Net_Smtp_SmtpCommandException">SmtpCommandException</a>.

## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpCommandException">SmtpCommandException Class</a><br /><a href="Overload_MailKit_Net_Smtp_SmtpCommandException__ctor">SmtpCommandException Overload</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />