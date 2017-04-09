# SmtpCapabilities Enumeration
 

Capabilities supported by an SMTP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum SmtpCapabilities
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.None">**None**</td><td>0</td><td>The server does not support any additional extensions.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.Size">**Size**</td><td>1</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc1870">SIZE</a> extension and may have a maximum message size limitation (see <a href="P_MailKit_Net_Smtp_SmtpClient_MaxSize">MaxSize</a>).</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.Dsn">**Dsn**</td><td>2</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc1891">DSN</a> extension, allowing clients to specify which (if any) recipients they would like to receive delivery notifications for.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.EnhancedStatusCodes">**EnhancedStatusCodes**</td><td>4</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2034">ENHANCEDSTATUSCODES</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.Authentication">**Authentication**</td><td>8</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2554">AUTH</a> extension, allowing clients to authenticate via supported SASL mechanisms.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.EightBitMime">**EightBitMime**</td><td>16</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2821">8BITMIME</a> extension, allowing clients to send messages using the "8bit" Content-Transfer-Encoding.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.Pipelining">**Pipelining**</td><td>32</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2920">PIPELINING</a> extension, allowing clients to send multiple commands at once in order to reduce round-trip latency.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.BinaryMime">**BinaryMime**</td><td>64</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3030">BINARYMIME</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.Chunking">**Chunking**</td><td>128</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3030">CHUNKING</a> extension, allowing clients to upload messages in chunks.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.StartTLS">**StartTLS**</td><td>256</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3207">STARTTLS</a> extension, allowing clients to switch to an encrypted SSL/TLS connection after connecting.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpCapabilities.UTF8">**UTF8**</td><td>512</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6531">SMTPUTF8</a> extension.</td></tr></table>

## Remarks
Capabilities are read as part of the response to the EHLO command that is issued during the connection phase of the <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a>.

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
<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />