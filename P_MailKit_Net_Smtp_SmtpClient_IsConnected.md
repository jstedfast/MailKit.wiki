# SmtpClient.IsConnected Property 
 

Get whether or not the client is currently connected to an SMTP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override bool IsConnected { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the client is connected; otherwise, `false`.

#### Implements
<a href="P_MailKit_IMailService_IsConnected">IMailService.IsConnected</a><br />

## Remarks

The IsConnected state is set to `true` immediately after one of the <a href="Overload_MailKit_Net_Smtp_SmtpClient_Connect.htm">Connect</a> methods succeeds and is not set back to `false` until either the client is disconnected via <a href="M_MailKit_Net_Smtp_SmtpClient_Disconnect">Disconnect(Boolean, CancellationToken)</a> or until an <a href="T_MailKit_Net_Smtp_SmtpProtocolException">SmtpProtocolException</a> is thrown while attempting to read or write to the underlying network socket.

When an <a href="T_MailKit_Net_Smtp_SmtpProtocolException">SmtpProtocolException</a> is caught, the connection state of the <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a> should be checked before continuing.


## Examples

**C#**<br />
``` C#
public static void SendMessage (MimeMessage message)
{
    using (var client = new SmtpClient ()) {
        try {
            client.Connect ("smtp.gmail.com", 465, SecureSocketOptions.SslOnConnect);
        } catch (SmtpCommandException ex) {
            Console.WriteLine ("Error trying to connect: {0}", ex.Message);
            Console.WriteLine ("\tStatusCode: {0}", ex.StatusCode);
            return;
        } catch (SmtpProtocolException ex) {
            Console.WriteLine ("Protocol error while trying to connect: {0}", ex.Message);
            return;
        }

        // Note: Not all SMTP servers support authentication, but GMail does.
        if (client.Capabilities.HasFlag (SmtpCapabilities.Authentication)) {
            try {
                client.Authenticate ("username", "password");
            } catch (AuthenticationException ex) {
                Console.WriteLine ("Invalid user name or password.");
                return;
            } catch (SmtpCommandException ex) {
                Console.WriteLine ("Error trying to authenticate: {0}", ex.Message);
                Console.WriteLine ("\tStatusCode: {0}", ex.StatusCode);
                return;
            } catch (SmtpProtocolException ex) {
                Console.WriteLine ("Protocol error while trying to authenticate: {0}", ex.Message);
                return;
            }
        }

        try {
            client.Send (message);
        } catch (SmtpCommandException ex) {
            Console.WriteLine ("Error sending message: {0}", ex.Message);
            Console.WriteLine ("\tStatusCode: {0}", ex.StatusCode);

            switch (ex.ErrorCode) {
            case SmtpErrorCode.RecipientNotAccepted:
                Console.WriteLine ("\tRecipient not accepted: {0}", ex.Mailbox);
                break;
            case SmtpErrorCode.SenderNotAccepted:
                Console.WriteLine ("\tSender not accepted: {0}", ex.Mailbox);
                break;
            case SmtpErrorCode.MessageNotAccepted:
                Console.WriteLine ("\tMessage not accepted.");
                break;
            }
        } catch (SmtpProtocolException ex) {
            Console.WriteLine ("Protocol error while sending message: {0}", ex.Message);
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />