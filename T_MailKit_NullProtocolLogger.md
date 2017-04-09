# NullProtocolLogger Class
 

A protocol logger that does not log to anywhere.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.NullProtocolLogger<br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public sealed class NullProtocolLogger : IProtocolLogger, 
	IDisposable
```

The NullProtocolLogger type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_NullProtocolLogger__ctor">NullProtocolLogger</a></td><td>
Initializes a new instance of the NullProtocolLogger class.</td></tr></table>&nbsp;
<a href="#nullprotocollogger-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_NullProtocolLogger_Dispose">Dispose</a></td><td>
Releases all resource used by the NullProtocolLogger object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_NullProtocolLogger_LogClient">LogClient</a></td><td>
Logs a sequence of bytes sent by the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_NullProtocolLogger_LogConnect">LogConnect</a></td><td>
Logs a connection to the specified URI.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_NullProtocolLogger_LogServer">LogServer</a></td><td>
Logs a sequence of bytes sent by the server.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#nullprotocollogger-class">Back to Top</a>

## Remarks
By default, the <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a>, <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a>, and <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> all use a NullProtocolLogger.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />