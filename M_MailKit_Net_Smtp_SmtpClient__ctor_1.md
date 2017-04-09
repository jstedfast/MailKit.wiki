# SmtpClient Constructor (IProtocolLogger)
 

Initializes a new instance of the <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public SmtpClient(
	IProtocolLogger protocolLogger
)
```


#### Parameters
&nbsp;<dl><dt>protocolLogger</dt><dd>Type: <a href="T_MailKit_IProtocolLogger">MailKit.IProtocolLogger</a><br />The protocol logger.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*protocolLogger* is `null`.</td></tr></table>

## Remarks
Before you can send messages with the <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a>, you must first call one of the <a href="Overload_MailKit_Net_Smtp_SmtpClient_Connect.htm">Connect</a> methods. Depending on whether the SMTP server requires authenticating or not, you may also need to authenticate using one of the <a href="Overload_MailKit_Net_Smtp_SmtpClient_Authenticate.htm">Authenticate</a> methods.

## Examples

**C#**<br />
``` C#
public static void SendMessage (MimeMessage message)
{
    using (var client = new SmtpClient (new ProtocolLogger ("smtp.log"))) {
        client.Connect ("smtp.gmail.com", 465, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Send (message);

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="Overload_MailKit_Net_Smtp_SmtpClient__ctor">SmtpClient Overload</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />