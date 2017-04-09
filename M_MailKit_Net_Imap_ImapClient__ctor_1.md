# ImapClient Constructor (IProtocolLogger)
 

Initializes a new instance of the <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public ImapClient(
	IProtocolLogger protocolLogger
)
```


#### Parameters
&nbsp;<dl><dt>protocolLogger</dt><dd>Type: <a href="T_MailKit_IProtocolLogger">MailKit.IProtocolLogger</a><br />The protocol logger.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*protocolLogger* is `null`.</td></tr></table>

## Remarks
Before you can retrieve messages with the <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a>, you must first call one of the <a href="Overload_MailKit_Net_Imap_ImapClient_Connect.htm">Connect</a> methods and then authenticate with the one of the <a href="Overload_MailKit_Net_Imap_ImapClient_Authenticate.htm">Authenticate</a> methods.

## Examples

**C#**<br />
``` C#
public static void DownloadMessages ()
{
    using (var client = new ImapClient (new ProtocolLogger ("imap.log"))) {
        client.Connect ("imap.gmail.com", 993, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Inbox.Open (FolderAccess.ReadOnly);

        var uids = client.Inbox.Search (SearchQuery.All);

        foreach (var uid in uids) {
            var message = client.Inbox.GetMessage (uid);

            // write the message to a file
            message.WriteTo (string.Format ("{0}.eml", uid));
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapClient__ctor">ImapClient Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />