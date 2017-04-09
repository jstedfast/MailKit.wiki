# SmtpClient.QueryCapabilitiesAfterAuthenticating Property 
 

Get or set whether or not the capabilities should be re-queried after authenticating.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public bool QueryCapabilitiesAfterAuthenticating { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the capabilities should be re-queried after authenticating; otherwise, `false`.

## Remarks

Certain servers do not properly follow the specification and break if an `EHLO` command is sent after authenticating, causing the sending of mail to fail with various errors, typically suggesting an invalid state.

Since the SMTP SASL specifications specifically state that clients should re-query the capabilities after successfully authenticating, the default is `true`.


## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />