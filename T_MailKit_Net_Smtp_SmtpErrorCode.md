# SmtpErrorCode Enumeration
 

An enumeration of the possible error codes that may be reported by a <a href="T_MailKit_Net_Smtp_SmtpCommandException">SmtpCommandException</a>.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public enum SmtpErrorCode
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpErrorCode.MessageNotAccepted">**MessageNotAccepted**</td><td>0</td><td>The message was not accepted for delivery. This may happen if the server runs out of available disk space.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpErrorCode.SenderNotAccepted">**SenderNotAccepted**</td><td>1</td><td>The sender's mailbox address was not accepted. Check the <a href="P_MailKit_Net_Smtp_SmtpCommandException_Mailbox">Mailbox</a> property for the mailbox used as the sender's mailbox address.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpErrorCode.RecipientNotAccepted">**RecipientNotAccepted**</td><td>2</td><td>A recipient's mailbox address was not accepted. Check the <a href="P_MailKit_Net_Smtp_SmtpCommandException_Mailbox">Mailbox</a> property for the particular recipient mailbox that was not acccepted.</td></tr><tr><td /><td target="F:MailKit.Net.Smtp.SmtpErrorCode.UnexpectedStatusCode">**UnexpectedStatusCode**</td><td>3</td><td>An unexpected status code was returned by the server. For more details, the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property may provide some additional hints.</td></tr></table>

## Remarks
An enumeration of the possible error codes that may be reported by a <a href="T_MailKit_Net_Smtp_SmtpCommandException">SmtpCommandException</a>.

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
<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />