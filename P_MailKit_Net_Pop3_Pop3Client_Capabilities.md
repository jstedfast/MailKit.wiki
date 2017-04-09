# Pop3Client.Capabilities Property 
 

Gets the capabilities supported by the POP3 server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Pop3Capabilities Capabilities { get; set; }
```


#### Property Value
Type: <a href="T_MailKit_Net_Pop3_Pop3Capabilities">Pop3Capabilities</a><br />The capabilities.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Capabilities cannot be enabled, they may only be disabled.</td></tr></table>

## Remarks
The capabilities will not be known until a successful connection has been made and may change once the client is authenticated.

## Examples

**C#**<br />
``` C#
public static void PrintCapabilities ()
{
    using (var client = new Pop3Client ()) {
        client.Connect ("pop.gmail.com", 995, SecureSocketOptions.SslOnConnect);

        if (client.Capabilities.HasFlag (Pop3Capabilities.SASL)) {
            var mechanisms = string.Join (", ", client.AuthenticationMechanisms);
            Console.WriteLine ("The POP3 server supports the following SASL mechanisms: {0}", mechanisms);

            // Note: if we don't want MailKit to use a particular SASL mechanism, we can disable it like this:
            client.AuthenticationMechanisms.Remove ("XOAUTH2");
        }

        client.Authenticate ("username", "password");

        if (client.Capabilities.HasFlag (Pop3Capabilities.Apop))
            Console.WriteLine ("The server supports APOP authentication.");

        if (client.Capabilities.HasFlag (Pop3Capabilities.Expire)) {
            if (client.ExpirePolicy > 0)
                Console.WriteLine ("The POP3 server automatically expires messages after {0} days", client.ExpirePolicy);
            else
                Console.WriteLine ("The POP3 server will never expire messages.");
        }

        if (client.Capabilities.HasFlag (Pop3Capabilities.LoginDelay))
            Console.WriteLine ("The minimum number of seconds between login attempts is {0}.", client.LoginDelay);

        if (client.Capabilities.HasFlag (Pop3Capabilities.Pipelining))
            Console.WriteLine ("The POP3 server can pipeline commands, so using client.GetMessages() will be faster.");

        if (client.Capabilities.HasFlag (Pop3Capabilities.Top))
            Console.WriteLine ("The POP3 server supports the TOP command, so it's possible to download message headers.");

        if (client.Capabilities.HasFlag (Pop3Capabilities.UIDL))
            Console.WriteLine ("The POP3 server supports the UIDL command which means we can track messages by UID.");

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />