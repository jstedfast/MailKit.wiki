# Pop3Client Constructor (IProtocolLogger)
 

Initializes a new instance of the <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Pop3Client(
	IProtocolLogger protocolLogger
)
```


#### Parameters
&nbsp;<dl><dt>protocolLogger</dt><dd>Type: <a href="T_MailKit_IProtocolLogger">MailKit.IProtocolLogger</a><br />The protocol logger.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*protocolLogger* is `null`.</td></tr></table>

## Remarks
Before you can retrieve messages with the <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a>, you must first call one of the <a href="Overload_MailKit_Net_Pop3_Pop3Client_Connect.htm">Connect</a> methods and authenticate using one of the <a href="Overload_MailKit_Net_Pop3_Pop3Client_Authenticate.htm">Authenticate</a> methods.

## Examples

**C#**<br />
``` C#
public static void DownloadMessages ()
{
    using (var client = new Pop3Client (new ProtocolLogger ("pop3.log"))) {
        client.Connect ("pop.gmail.com", 995, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        for (int i = 0; i < client.Count; i++) {
            var message = client.GetMessage (i);

            // write the message to a file
            message.WriteTo (string.Format ("{0}.msg", i));

            // mark the message for deletion
            client.DeleteMessage (i);
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="Overload_MailKit_Net_Pop3_Pop3Client__ctor">Pop3Client Overload</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />