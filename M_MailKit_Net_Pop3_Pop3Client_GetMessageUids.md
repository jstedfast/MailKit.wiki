# Pop3Client.GetMessageUids Method 
 

Get the full list of available message UIDs.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override IList<string> GetMessageUids(
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The message uids.

#### Implements
<a href="M_MailKit_IMailSpool_GetMessageUids">IMailSpool.GetMessageUids(CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> is not authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The POP3 server does not support the UIDL extension.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Pop3_Pop3CommandException">Pop3CommandException</a></td><td>The POP3 command failed.</td></tr><tr><td><a href="T_MailKit_Net_Pop3_Pop3ProtocolException">Pop3ProtocolException</a></td><td>A POP3 protocol error occurred.</td></tr></table>

## Remarks

Gets the full list of available message UIDs.
&nbsp;<table><tr><th>![Caution](media/AlertCaution.png) Caution</th></tr><tr><td>Not all servers support UIDs, so you should first check the <a href="P_MailKit_Net_Pop3_Pop3Client_Capabilities">Capabilities</a> property for the <a href="T_MailKit_Net_Pop3_Pop3Capabilities">UIDL</a> flag or the <a href="P_MailKit_Net_Pop3_Pop3Client_SupportsUids">SupportsUids</a> convenience property.</td></tr></table>

## Examples

**C#**<br />
``` C#
public static void DownloadNewMessages (HashSet<string> previouslyDownloadedUids)
{
    using (var client = new Pop3Client ()) {
        client.Connect ("pop.gmail.com", 995, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        if (!client.Capabilities.HasFlag (Pop3Capabilities.UIDL))
            throw new Exception ("The POP3 server does not support UIDs!");

        var uids = client.GetMessageUids ();

        for (int i = 0; i < client.Count; i++) {
            // check that we haven't already downloaded this message
            // in a previous session
            if (previouslyDownloadedUids.Contains (uids[i]))
                continue;

            var message = client.GetMessage (i);

            // write the message to a file
            message.WriteTo (string.Format ("{0}.msg", uids[i]));

            // add the message uid to our list of downloaded uids
            previouslyDownloadedUids.Add (uids[i]);
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />