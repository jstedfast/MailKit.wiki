# SmtpClient.OnSenderAccepted Method 
 

Invoked when the sender is accepted by the SMTP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected virtual void OnSenderAccepted(
	MimeMessage message,
	MailboxAddress mailbox,
	SmtpResponse response
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="T_MimeKit_MimeMessage">MimeKit.MimeMessage</a><br />The message being sent.</dd><dt>mailbox</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The mailbox used in the `MAIL FROM` command.</dd><dt>response</dt><dd>Type: <a href="T_MailKit_Net_Smtp_SmtpResponse">MailKit.Net.Smtp.SmtpResponse</a><br />The response to the `MAIL FROM` command.</dd></dl>

## Remarks
The default implementation does nothing.

## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />