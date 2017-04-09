# IProtocolLogger Interface
 

An interface for logging protocols.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public interface IProtocolLogger : IDisposable
```

The IProtocolLogger type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IProtocolLogger_LogClient">LogClient</a></td><td>
Logs a sequence of bytes sent by the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IProtocolLogger_LogConnect">LogConnect</a></td><td>
Logs a connection to the specified URI.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IProtocolLogger_LogServer">LogServer</a></td><td>
Logs a sequence of bytes sent by the server.</td></tr></table>&nbsp;
<a href="#iprotocollogger-interface">Back to Top</a>

## Remarks
An interface for logging protocols.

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
<a href="N_MailKit">MailKit Namespace</a><br />