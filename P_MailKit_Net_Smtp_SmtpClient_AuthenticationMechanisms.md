# SmtpClient.AuthenticationMechanisms Property 
 

Get the authentication mechanisms supported by the SMTP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override HashSet<string> AuthenticationMechanisms { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The authentication mechanisms.

#### Implements
<a href="P_MailKit_IMailService_AuthenticationMechanisms">IMailService.AuthenticationMechanisms</a><br />

## Remarks

The authentication mechanisms are queried as part of the connection process.
&nbsp;<table><tr><th>![Tip](media/AlertNote.png) Tip</th></tr><tr><td>To prevent the usage of certain authentication mechanisms, simply remove them from the AuthenticationMechanisms hash set before authenticating.</td></tr></table>

## Examples

**C#**<br />
``` C#
public static void PrintCapabilities ()
{
    using (var client = new SmtpClient ()) {
        client.Connect ("smtp.gmail.com", 465, SecureSocketOptions.SslOnConnect);

        if (client.Capabilities.HasFlag (SmtpCapabilities.Authentication)) {
            var mechanisms = string.Join (", ", client.AuthenticationMechanisms);
            Console.WriteLine ("The SMTP server supports the following SASL mechanisms: {0}", mechanisms);

            // Note: if we don't want MailKit to use a particular SASL mechanism, we can disable it like this:
            client.AuthenticationMechanisms.Remove ("XOAUTH2");

            client.Authenticate ("username", "password");
        }

        if (client.Capabilities.HasFlag (SmtpCapabilities.Size))
            Console.WriteLine ("The SMTP server has a size restriction on messages: {0}.", client.MaxSize);

        if (client.Capabilities.HasFlag (SmtpCapabilities.Dsn))
            Console.WriteLine ("The SMTP server supports delivery-status notifications.");

        if (client.Capabilities.HasFlag (SmtpCapabilities.EightBitMime))
            Console.WriteLine ("The SMTP server supports Content-Transfer-Encoding: 8bit");

        if (client.Capabilities.HasFlag (SmtpCapabilities.BinaryMime))
            Console.WriteLine ("The SMTP server supports Content-Transfer-Encoding: binary");

        if (client.Capabilities.HasFlag (SmtpCapabilities.UTF8))
            Console.WriteLine ("The SMTP server supports UTF-8 in message headers.");

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />