# SmtpClient.OnNoRecipientsAccepted Method 
 

Invoked only when no recipients were accepted by the SMTP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected virtual void OnNoRecipientsAccepted(
	MimeMessage message
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="T_MimeKit_MimeMessage">MimeKit.MimeMessage</a><br />The message being sent.</dd></dl>

## Remarks
If <a href="M_MailKit_Net_Smtp_SmtpClient_OnRecipientNotAccepted">OnRecipientNotAccepted(MimeMessage, MailboxAddress, SmtpResponse)</a> is overridden to not throw an exception, this method should be overridden to throw an appropriate exception instead.

## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />