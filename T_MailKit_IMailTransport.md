# IMailTransport Interface
 

An interface for sending messages.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public interface IMailTransport : IMailService, 
	IDisposable
```

The IMailTransport type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_AuthenticationMechanisms">AuthenticationMechanisms</a></td><td>
Get the authentication mechanisms supported by the message service.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_ClientCertificates">ClientCertificates</a></td><td>
Get or set the client SSL certificates.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsAuthenticated">IsAuthenticated</a></td><td>
Get whether or not the client is currently authenticated with the mail server.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsConnected">IsConnected</a></td><td>
Get whether or not the service is currently connected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsSecure">IsSecure</a></td><td>
Get whether or not the connection is secure (typically via SSL or TLS).
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_LocalEndPoint">LocalEndPoint</a></td><td>
Get or set the local IP end point to use when connecting to the remote host.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_IMailService_ServerCertificateValidationCallback">ServerCertificateValidationCallback</a></td><td>
Get or sets a callback function to validate the server certificate.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the folder.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_Timeout">Timeout</a></td><td>
Get or set the timeout for network streaming operations, in milliseconds.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr></table>&nbsp;
<a href="#imailtransport-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_Authenticate">Authenticate(ICredentials, CancellationToken)</a></td><td>
Authenticate using the supplied credentials.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_IMailService_Authenticate_1">Authenticate(String, String, CancellationToken)</a></td><td>
Authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_Authenticate_2">Authenticate(Encoding, ICredentials, CancellationToken)</a></td><td>
Authenticate using the supplied credentials.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_Authenticate_3">Authenticate(Encoding, String, String, CancellationToken)</a></td><td>
Authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_AuthenticateAsync">AuthenticateAsync(ICredentials, CancellationToken)</a></td><td>
Asynchronously authenticate using the supplied credentials.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_AuthenticateAsync_1">AuthenticateAsync(String, String, CancellationToken)</a></td><td>
Asynchronously authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_AuthenticateAsync_2">AuthenticateAsync(Encoding, ICredentials, CancellationToken)</a></td><td>
Asynchronously authenticate using the supplied credentials.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_AuthenticateAsync_3">AuthenticateAsync(Encoding, String, String, CancellationToken)</a></td><td>
Asynchronously authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_Connect">Connect(String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_Connect_1">Connect(String, Int32, Boolean, CancellationToken)</a></td><td>
Establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_ConnectAsync">ConnectAsync(String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_ConnectAsync_1">ConnectAsync(String, Int32, Boolean, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_Disconnect">Disconnect</a></td><td>
Disconnect the service.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_DisconnectAsync">DisconnectAsync</a></td><td>
Asynchronously disconnect the service.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_NoOp">NoOp</a></td><td>
Ping the message service to keep the connection alive.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_NoOpAsync">NoOpAsync</a></td><td>
Asynchronously ping the mail server to keep the connection alive.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailTransport_Send_3">Send(MimeMessage, CancellationToken, ITransferProgress)</a></td><td>
Send the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailTransport_Send_1">Send(FormatOptions, MimeMessage, CancellationToken, ITransferProgress)</a></td><td>
Send the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailTransport_Send_2">Send(MimeMessage, MailboxAddress, IEnumerable(MailboxAddress), CancellationToken, ITransferProgress)</a></td><td>
Send the specified message using the supplied sender and recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailTransport_Send">Send(FormatOptions, MimeMessage, MailboxAddress, IEnumerable(MailboxAddress), CancellationToken, ITransferProgress)</a></td><td>
Send the specified message using the supplied sender and recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailTransport_SendAsync_3">SendAsync(MimeMessage, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously send the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailTransport_SendAsync_1">SendAsync(FormatOptions, MimeMessage, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously send the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailTransport_SendAsync_2">SendAsync(MimeMessage, MailboxAddress, IEnumerable(MailboxAddress), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously send the specified message using the supplied sender and recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailTransport_SendAsync">SendAsync(FormatOptions, MimeMessage, MailboxAddress, IEnumerable(MailboxAddress), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously send the specified message using the supplied sender and recipients.</td></tr></table>&nbsp;
<a href="#imailtransport-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Authenticated">Authenticated</a></td><td>
Occurs when the client has been successfully authenticated.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Connected">Connected</a></td><td>
Occurs when the client has been successfully connected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Disconnected">Disconnected</a></td><td>
Occurs when the client has been disconnected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailTransport_MessageSent">MessageSent</a></td><td>
Occurs when a message is successfully sent via the transport.</td></tr></table>&nbsp;
<a href="#imailtransport-interface">Back to Top</a>

## Remarks
An interface for sending messages.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />