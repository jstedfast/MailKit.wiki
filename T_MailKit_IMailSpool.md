# IMailSpool Interface
 

An interface for retreiving messages from a spool.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public interface IMailSpool : IMailService, 
	IDisposable, IEnumerable<MimeMessage>, IEnumerable
```

The IMailSpool type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_AuthenticationMechanisms">AuthenticationMechanisms</a></td><td>
Get the authentication mechanisms supported by the message service.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_ClientCertificates">ClientCertificates</a></td><td>
Get or set the client SSL certificates.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailSpool_Count">Count</a></td><td>
Get the number of messages available in the message spool.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsAuthenticated">IsAuthenticated</a></td><td>
Get whether or not the client is currently authenticated with the mail server.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsConnected">IsConnected</a></td><td>
Get whether or not the service is currently connected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsSecure">IsSecure</a></td><td>
Get whether or not the connection is secure (typically via SSL or TLS).
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_LocalEndPoint">LocalEndPoint</a></td><td>
Get or set the local IP end point to use when connecting to the remote host.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_IMailService_ServerCertificateValidationCallback">ServerCertificateValidationCallback</a></td><td>
Get or sets a callback function to validate the server certificate.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailSpool_SupportsUids">SupportsUids</a></td><td>
Get whether or not the service supports referencing messages by UIDs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the folder.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_Timeout">Timeout</a></td><td>
Get or set the timeout for network streaming operations, in milliseconds.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr></table>&nbsp;
<a href="#imailspool-interface">Back to Top</a>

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
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteAllMessages">DeleteAllMessages</a></td><td>
Mark all messages for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteAllMessagesAsync">DeleteAllMessagesAsync</a></td><td>
Asynchronously mark all messages for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessage">DeleteMessage(Int32, CancellationToken)</a></td><td>
Mark the specified message for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessage_1">DeleteMessage(String, CancellationToken)</a></td><td> **Obsolete. **
Mark the specified message for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessageAsync">DeleteMessageAsync(Int32, CancellationToken)</a></td><td>
Asynchronously mark the specified message for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessageAsync_1">DeleteMessageAsync(String, CancellationToken)</a></td><td> **Obsolete. **
Asynchronously mark the specified message for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessages">DeleteMessages(IList(Int32), CancellationToken)</a></td><td>
Mark the specified messages for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessages_1">DeleteMessages(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Mark the specified messages for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessages_2">DeleteMessages(Int32, Int32, CancellationToken)</a></td><td>
Mark the specified range of messages for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessagesAsync">DeleteMessagesAsync(IList(Int32), CancellationToken)</a></td><td>
Asynchronously mark the specified messages for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessagesAsync_1">DeleteMessagesAsync(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously mark the specified messages for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_DeleteMessagesAsync_2">DeleteMessagesAsync(Int32, Int32, CancellationToken)</a></td><td>
Asynchronously mark the specified range of messages for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_Disconnect">Disconnect</a></td><td>
Disconnect the service.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_DisconnectAsync">DisconnectAsync</a></td><td>
Asynchronously disconnect the service.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/s793z9y2" target="_blank">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MimeKit_MimeMessage">MimeMessage</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessage_1">GetMessage(String, CancellationToken)</a></td><td> **Obsolete. **
Get the message with the specified UID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessage">GetMessage(Int32, CancellationToken, ITransferProgress)</a></td><td>
Get the message at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageAsync_1">GetMessageAsync(String, CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the message with the specified UID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageAsync">GetMessageAsync(Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the message at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageCount">GetMessageCount</a></td><td> **Obsolete. **
Get the number of messages available in the message spool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageCountAsync">GetMessageCountAsync</a></td><td> **Obsolete. **
Asynchronously get the number of messages available in the message spool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeaders">GetMessageHeaders(IList(Int32), CancellationToken)</a></td><td>
Get the headers for the specified messages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeaders_1">GetMessageHeaders(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Get the headers for the specified messages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeaders_3">GetMessageHeaders(Int32, CancellationToken)</a></td><td>
Get the headers for the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeaders_4">GetMessageHeaders(String, CancellationToken)</a></td><td> **Obsolete. **
Get the headers for the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeaders_2">GetMessageHeaders(Int32, Int32, CancellationToken)</a></td><td>
Get the headers of the messages within the specified range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeadersAsync">GetMessageHeadersAsync(IList(Int32), CancellationToken)</a></td><td>
Asynchronously get the headers for the specified messages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeadersAsync_1">GetMessageHeadersAsync(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the headers for the specified messages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeadersAsync_3">GetMessageHeadersAsync(Int32, CancellationToken)</a></td><td>
Asynchronously get the headers for the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeadersAsync_4">GetMessageHeadersAsync(String, CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the headers for the specified message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageHeadersAsync_2">GetMessageHeadersAsync(Int32, Int32, CancellationToken)</a></td><td>
Get the headers of the messages within the specified range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessages_1">GetMessages(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Get the messages with the specified UIDs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessages">GetMessages(IList(Int32), CancellationToken, ITransferProgress)</a></td><td>
Get the messages at the specified indexes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessages_2">GetMessages(Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Get the messages within the specified range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessagesAsync_1">GetMessagesAsync(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the messages with the specified UIDs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessagesAsync">GetMessagesAsync(IList(Int32), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the messages at the specified indexes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessagesAsync_2">GetMessagesAsync(Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the messages within the specified range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageSize">GetMessageSize(Int32, CancellationToken)</a></td><td>
Get the size of the specified message, in bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageSize_1">GetMessageSize(String, CancellationToken)</a></td><td> **Obsolete. **
Get the size of the specified message, in bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageSizeAsync">GetMessageSizeAsync(Int32, CancellationToken)</a></td><td>
Asynchronously get the size of the specified message, in bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageSizeAsync_1">GetMessageSizeAsync(String, CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the size of the specified message, in bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageSizes">GetMessageSizes</a></td><td>
Get the sizes for all available messages, in bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageSizesAsync">GetMessageSizesAsync</a></td><td>
Asynchronously get the sizes for all available messages, in bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageUid">GetMessageUid</a></td><td>
Get the UID of the message at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageUidAsync">GetMessageUidAsync</a></td><td>
Asynchronously get the UID of the message at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageUids">GetMessageUids</a></td><td>
Get the full list of available message UIDs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetMessageUidsAsync">GetMessageUidsAsync</a></td><td>
Asynchronously get the full list of available message UIDs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetStream">GetStream</a></td><td>
Get the message or header stream at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetStreamAsync">GetStreamAsync</a></td><td>
Asynchronously get the message or header stream at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetStreams">GetStreams(IList(Int32), Boolean, CancellationToken, ITransferProgress)</a></td><td>
Get the message or header streams at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetStreams_1">GetStreams(Int32, Int32, Boolean, CancellationToken, ITransferProgress)</a></td><td>
Get the message or header streams within the specified range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetStreamsAsync">GetStreamsAsync(IList(Int32), Boolean, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the message or header streams at the specified indexes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_GetStreamsAsync_1">GetStreamsAsync(Int32, Int32, Boolean, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the message or header streams within the specified range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_NoOp">NoOp</a></td><td>
Ping the message service to keep the connection alive.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_NoOpAsync">NoOpAsync</a></td><td>
Asynchronously ping the mail server to keep the connection alive.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_Reset">Reset</a></td><td>
Reset the state of all messages marked for deletion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailSpool_ResetAsync">ResetAsync</a></td><td>
Asynchronously reset the state of all messages marked for deletion.</td></tr></table>&nbsp;
<a href="#imailspool-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Authenticated">Authenticated</a></td><td>
Occurs when the client has been successfully authenticated.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Connected">Connected</a></td><td>
Occurs when the client has been successfully connected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Disconnected">Disconnected</a></td><td>
Occurs when the client has been disconnected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr></table>&nbsp;
<a href="#imailspool-interface">Back to Top</a>

## Remarks
An interface for retreiving messages from a spool.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />