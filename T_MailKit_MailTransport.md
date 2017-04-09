# MailTransport Class
 

An abstract mail transport implementation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MailKit_MailService">MailKit.MailService</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MailKit.MailTransport<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Net_Smtp_SmtpClient">MailKit.Net.Smtp.SmtpClient</a><br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public abstract class MailTransport : MailService, 
	IMailTransport, IMailService, IDisposable
```

The MailTransport type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailTransport__ctor">MailTransport</a></td><td>
Initializes a new instance of the MailTransport class.</td></tr></table>&nbsp;
<a href="#mailtransport-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_AuthenticationMechanisms">AuthenticationMechanisms</a></td><td>
Gets the authentication mechanisms supported by the mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_ClientCertificates">ClientCertificates</a></td><td>
Gets or sets the client SSL certificates.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_IsAuthenticated">IsAuthenticated</a></td><td>
Get whether or not the client is currently authenticated with the mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_IsConnected">IsConnected</a></td><td>
Gets whether or not the client is currently connected to an mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_IsSecure">IsSecure</a></td><td>
Get whether or not the connection is secure (typically via SSL or TLS).
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_LocalEndPoint">LocalEndPoint</a></td><td>
Get or set the local IP end point to use when connecting to the remote host.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MailKit_MailService_Protocol">Protocol</a></td><td>
Gets the protocol supported by the message service.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_ProtocolLogger">ProtocolLogger</a></td><td>
Get the protocol logger.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_MailService_ServerCertificateValidationCallback">ServerCertificateValidationCallback</a></td><td>
Get or sets a callback function to validate the server certificate.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_SslProtocols">SslProtocols</a></td><td>
Gets or sets the SSL/TLS protocols that the client is allowed to use.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the service.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_Timeout">Timeout</a></td><td>
Gets or sets the timeout for network streaming operations, in milliseconds.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr></table>&nbsp;
<a href="#mailtransport-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Authenticate">Authenticate(ICredentials, CancellationToken)</a></td><td>
Authenticates using the supplied credentials.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailService_Authenticate_1">Authenticate(String, String, CancellationToken)</a></td><td>
Authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Authenticate_2">Authenticate(Encoding, ICredentials, CancellationToken)</a></td><td>
Authenticates using the supplied credentials.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Authenticate_3">Authenticate(Encoding, String, String, CancellationToken)</a></td><td>
Authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_AuthenticateAsync">AuthenticateAsync(ICredentials, CancellationToken)</a></td><td>
Asynchronously authenticates using the supplied credentials.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_AuthenticateAsync_1">AuthenticateAsync(String, String, CancellationToken)</a></td><td>
Asynchronously authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_AuthenticateAsync_2">AuthenticateAsync(Encoding, ICredentials, CancellationToken)</a></td><td>
Asynchronously authenticates using the supplied credentials.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_AuthenticateAsync_3">AuthenticateAsync(Encoding, String, String, CancellationToken)</a></td><td>
Asynchronously authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailService_Connect_2">Connect(Uri, CancellationToken)</a></td><td>
Establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailService_Connect">Connect(String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Connect_1">Connect(String, Int32, Boolean, CancellationToken)</a></td><td>
Establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync_2">ConnectAsync(Uri, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync">ConnectAsync(String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync_1">ConnectAsync(String, Int32, Boolean, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailService_Disconnect">Disconnect</a></td><td>
Disconnects the service.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_DisconnectAsync">DisconnectAsync</a></td><td>
Asynchronously disconnects the service.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Dispose">Dispose()</a></td><td>
Releases all resource used by the <a href="T_MailKit_MailService">MailService</a> object.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_MailKit_MailService">MailService</a> and optionally releases the managed resources.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_Finalize">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="T_MailKit_MailService">MailService</a> is reclaimed by garbage collection.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_NoOp">NoOp</a></td><td>
Pings the mail server to keep the connection alive.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_NoOpAsync">NoOpAsync</a></td><td>
Asynchronously pings the mail server to keep the connection alive.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnAuthenticated">OnAuthenticated</a></td><td>
Raise the authenticated event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnConnected">OnConnected</a></td><td>
Raise the connected event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnDisconnected">OnDisconnected</a></td><td>
Raise the disconnected event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailTransport_OnMessageSent">OnMessageSent</a></td><td>
Raise the message sent event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailTransport_Send_3">Send(MimeMessage, CancellationToken, ITransferProgress)</a></td><td>
Sends the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailTransport_Send_1">Send(FormatOptions, MimeMessage, CancellationToken, ITransferProgress)</a></td><td>
Sends the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailTransport_Send_2">Send(MimeMessage, MailboxAddress, IEnumerable(MailboxAddress), CancellationToken, ITransferProgress)</a></td><td>
Sends the specified message using the supplied sender and recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailTransport_Send">Send(FormatOptions, MimeMessage, MailboxAddress, IEnumerable(MailboxAddress), CancellationToken, ITransferProgress)</a></td><td>
Sends the specified message using the supplied sender and recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailTransport_SendAsync_3">SendAsync(MimeMessage, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously sends the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailTransport_SendAsync_1">SendAsync(FormatOptions, MimeMessage, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously sends the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailTransport_SendAsync_2">SendAsync(MimeMessage, MailboxAddress, IEnumerable(MailboxAddress), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously sends the specified message using the supplied sender and recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailTransport_SendAsync">SendAsync(FormatOptions, MimeMessage, MailboxAddress, IEnumerable(MailboxAddress), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously sends the specified message using the supplied sender and recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#mailtransport-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Authenticated">Authenticated</a></td><td>
Occurs when the client has been successfully authenticated.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Connected">Connected</a></td><td>
Occurs when the client has been successfully connected.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Disconnected">Disconnected</a></td><td>
Occurs when the client gets disconnected.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailTransport_MessageSent">MessageSent</a></td><td>
Occurs when a message is successfully sent via the transport.</td></tr></table>&nbsp;
<a href="#mailtransport-class">Back to Top</a>

## Remarks
An abstract mail transport implementation.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />