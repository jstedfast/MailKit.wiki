# Pop3Capabilities Enumeration
 

Capabilities supported by a POP3 server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum Pop3Capabilities
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.None">**None**</td><td>0</td><td>The server does not support any additional extensions.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.Apop">**Apop**</td><td>1</td><td>The server supports <a href="https://tools.ietf.org/html/rfc1939#page-15">APOP</a> authentication.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.Expire">**Expire**</td><td>2</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2449">EXPIRE</a> extension and defines the expiration policy for messages (see <a href="P_MailKit_Net_Pop3_Pop3Client_ExpirePolicy">ExpirePolicy</a>).</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.LoginDelay">**LoginDelay**</td><td>4</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2449">LOGIN-DELAY</a> extension, allowing the server to specify to the client a minimum number of seconds between login attempts (see <a href="P_MailKit_Net_Pop3_Pop3Client_LoginDelay">LoginDelay</a>).</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.Pipelining">**Pipelining**</td><td>8</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2449">PIPELINING</a> extension, allowing the client to batch multiple requests to the server at at time.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.ResponseCodes">**ResponseCodes**</td><td>16</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2449">RESP-CODES</a> extension, allowing the server to provide clients with extended information in error responses.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.Sasl">**Sasl**</td><td>32</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2449">SASL</a> authentication extension, allowing the client to authenticate using the advertized authentication mechanisms (see <a href="P_MailKit_Net_Pop3_Pop3Client_AuthenticationMechanisms">AuthenticationMechanisms</a>).</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.StartTLS">**StartTLS**</td><td>64</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2595">STLS</a> extension, allowing clients to switch to an encrypted SSL/TLS connection after connecting.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.Top">**Top**</td><td>128</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc1939#page-11">TOP</a> command, allowing clients to fetch the headers plus an arbitrary number of lines.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.UIDL">**UIDL**</td><td>256</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc1939#page-12">UIDL</a> command, allowing the client to refer to messages via a UID as opposed to a sequence ID.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.User">**User**</td><td>512</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc1939#page-13">USER</a> authentication command, allowing the client to authenticate via a plain-text username and password command (not recommended unless no other authentication mechanisms exist).</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.UTF8">**UTF8**</td><td>1024</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6856">UTF8</a> extension, allowing clients to retrieve messages in the UTF-8 encoding.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.UTF8User">**UTF8User**</td><td>2048</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6856">UTF8=USER</a> extension, allowing clients to authenticate using UTF-8 encoded usernames and passwords.</td></tr><tr><td /><td target="F:MailKit.Net.Pop3.Pop3Capabilities.Lang">**Lang**</td><td>4096</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6856">LANG</a> extension, allowing clients to specify which language the server should use for error strings.</td></tr></table>

## Remarks
Capabilities are read as part of the response to the `CAPA` command that is issued during the connection and authentication phases of the <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a>.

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
<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />