# Pop3Client Class
 

A POP3 client that can be used to retrieve messages from a server.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MailKit_MailService">MailKit.MailService</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_MailSpool">MailKit.MailSpool</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MailKit.Net.Pop3.Pop3Client<br />
**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class Pop3Client : MailSpool
```

The Pop3Client type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client__ctor">Pop3Client()</a></td><td>
Initializes a new instance of the Pop3Client class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client__ctor_1">Pop3Client(IProtocolLogger)</a></td><td>
Initializes a new instance of the Pop3Client class.</td></tr></table>&nbsp;
<a href="#pop3client-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_AuthenticationMechanisms">AuthenticationMechanisms</a></td><td>
Gets the authentication mechanisms supported by the POP3 server.
 (Overrides <a href="P_MailKit_MailService_AuthenticationMechanisms">MailService.AuthenticationMechanisms</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_Capabilities">Capabilities</a></td><td>
Gets the capabilities supported by the POP3 server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_ClientCertificates">ClientCertificates</a></td><td>
Gets or sets the client SSL certificates.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_Count">Count</a></td><td>
Get the number of messages available in the message spool.
 (Overrides <a href="P_MailKit_MailSpool_Count">MailSpool.Count</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_ExpirePolicy">ExpirePolicy</a></td><td>
Gets the expiration policy.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_Implementation">Implementation</a></td><td>
Gets the implementation details of the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_IsAuthenticated">IsAuthenticated</a></td><td>
Get whether or not the client is currently authenticated with the POP3 server.
 (Overrides <a href="P_MailKit_MailService_IsAuthenticated">MailService.IsAuthenticated</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_IsConnected">IsConnected</a></td><td>
Gets whether or not the client is currently connected to an POP3 server.
 (Overrides <a href="P_MailKit_MailService_IsConnected">MailService.IsConnected</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_IsSecure">IsSecure</a></td><td>
Get whether or not the connection is secure (typically via SSL or TLS).
 (Overrides <a href="P_MailKit_MailService_IsSecure">MailService.IsSecure</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_LocalEndPoint">LocalEndPoint</a></td><td>
Get or set the local IP end point to use when connecting to the remote host.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_LoginDelay">LoginDelay</a></td><td>
Gets the minimum delay, in milliseconds, between logins.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_Protocol">Protocol</a></td><td>
Gets the protocol supported by the message service.
 (Overrides <a href="P_MailKit_MailService_Protocol">MailService.Protocol</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_ProtocolLogger">ProtocolLogger</a></td><td>
Get the protocol logger.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_MailService_ServerCertificateValidationCallback">ServerCertificateValidationCallback</a></td><td>
Get or sets a callback function to validate the server certificate.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_SslProtocols">SslProtocols</a></td><td>
Gets or sets the SSL/TLS protocols that the client is allowed to use.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_SupportsUids">SupportsUids</a></td><td>
Gets whether or not the Pop3Client supports referencing messages by UIDs.
 (Overrides <a href="P_MailKit_MailSpool_SupportsUids">MailSpool.SupportsUids</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the POP3 server.
 (Overrides <a href="P_MailKit_MailService_SyncRoot">MailService.SyncRoot</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_Timeout">Timeout</a></td><td>
Gets or sets the timeout for network streaming operations, in milliseconds.
 (Overrides <a href="P_MailKit_MailService_Timeout">MailService.Timeout</a>.)</td></tr></table>&nbsp;
<a href="#pop3client-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Authenticate">Authenticate(ICredentials, CancellationToken)</a></td><td>
Authenticates using the supplied credentials.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailService_Authenticate_1">Authenticate(String, String, CancellationToken)</a></td><td>
Authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_Authenticate">Authenticate(Encoding, ICredentials, CancellationToken)</a></td><td>
Authenticates using the supplied credentials.
 (Overrides <a href="M_MailKit_MailService_Authenticate_2">MailService.Authenticate(Encoding, ICredentials, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Authenticate_3">Authenticate(Encoding, String, String, CancellationToken)</a></td><td>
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
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Connect_1">Connect(String, Int32, Boolean, CancellationToken)</a></td><td>
Establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_Connect_1">Connect(String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Establish a connection to the specified POP3 or POP3/S server.
 (Overrides <a href="M_MailKit_MailService_Connect">MailService.Connect(String, Int32, SecureSocketOptions, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_Connect">Connect(Socket, String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Establish a connection to the specified POP3 or POP3/S server using the provided socket.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync_2">ConnectAsync(Uri, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync">ConnectAsync(String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync_1">ConnectAsync(String, Int32, Boolean, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_DeleteAllMessages">DeleteAllMessages</a></td><td>
Mark all messages for deletion.
 (Overrides <a href="M_MailKit_MailSpool_DeleteAllMessages">MailSpool.DeleteAllMessages(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_DeleteAllMessagesAsync">DeleteAllMessagesAsync</a></td><td>
Asynchronously mark all messages for deletion.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_DeleteMessage">DeleteMessage(Int32, CancellationToken)</a></td><td>
Mark the specified message for deletion.
 (Overrides <a href="M_MailKit_MailSpool_DeleteMessage">MailSpool.DeleteMessage(Int32, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_DeleteMessage_1">DeleteMessage(String, CancellationToken)</a></td><td> **Obsolete. **
Mark the specified message for deletion.
 (Overrides <a href="M_MailKit_MailSpool_DeleteMessage_1">MailSpool.DeleteMessage(String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_DeleteMessageAsync">DeleteMessageAsync(Int32, CancellationToken)</a></td><td>
Asynchronously mark the specified message for deletion.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_DeleteMessageAsync_1">DeleteMessageAsync(String, CancellationToken)</a></td><td> **Obsolete. **
Asynchronously mark the specified message for deletion.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_DeleteMessages">DeleteMessages(IList(Int32), CancellationToken)</a></td><td>
Mark the specified messages for deletion.
 (Overrides <a href="M_MailKit_MailSpool_DeleteMessages">MailSpool.DeleteMessages(IList(Int32), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_DeleteMessages_1">DeleteMessages(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Mark the specified messages for deletion.
 (Overrides <a href="M_MailKit_MailSpool_DeleteMessages_1">MailSpool.DeleteMessages(IList(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_DeleteMessages_2">DeleteMessages(Int32, Int32, CancellationToken)</a></td><td>
Mark the specified range of messages for deletion.
 (Overrides <a href="M_MailKit_MailSpool_DeleteMessages_2">MailSpool.DeleteMessages(Int32, Int32, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_DeleteMessagesAsync">DeleteMessagesAsync(IList(Int32), CancellationToken)</a></td><td>
Asynchronously mark the specified messages for deletion.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_DeleteMessagesAsync_1">DeleteMessagesAsync(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously mark the specified messages for deletion.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_DeleteMessagesAsync_2">DeleteMessagesAsync(Int32, Int32, CancellationToken)</a></td><td>
Asynchronously mark the specified range of messages for deletion.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_Disconnect">Disconnect</a></td><td>
Disconnect the service.
 (Overrides <a href="M_MailKit_MailService_Disconnect">MailService.Disconnect(Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_DisconnectAsync">DisconnectAsync</a></td><td>
Asynchronously disconnects the service.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Dispose">Dispose()</a></td><td>
Releases all resource used by the <a href="T_MailKit_MailService">MailService</a> object.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the Pop3Client and optionally releases the managed resources.
 (Overrides <a href="M_MailKit_MailService_Dispose_1">MailService.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_EnableUTF8">EnableUTF8</a></td><td>
Enable UTF8 mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_EnableUTF8Async">EnableUTF8Async</a></td><td>
Asynchronously enable UTF8 mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_Finalize">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="T_MailKit_MailService">MailService</a> is reclaimed by garbage collection.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator for the messages in the folder.
 (Overrides <a href="M_MailKit_MailSpool_GetEnumerator">MailSpool.GetEnumerator()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetLanguages">GetLanguages</a></td><td>
Get the list of languages supported by the POP3 server.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetLanguagesAsync">GetLanguagesAsync</a></td><td>
Asynchronously get the list of languages supported by the POP3 server.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessage_1">GetMessage(String, CancellationToken)</a></td><td> **Obsolete. **
Get the message with the specified UID.
 (Overrides <a href="M_MailKit_MailSpool_GetMessage_1">MailSpool.GetMessage(String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessage">GetMessage(Int32, CancellationToken, ITransferProgress)</a></td><td>
Get the message at the specified index.
 (Overrides <a href="M_MailKit_MailSpool_GetMessage">MailSpool.GetMessage(Int32, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageAsync_1">GetMessageAsync(String, CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the message with the specified UID.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageAsync">GetMessageAsync(Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the message at the specified index.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageCount">GetMessageCount</a></td><td> **Obsolete. **
Get the number of messages available in the message spool.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageCount">MailSpool.GetMessageCount(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageCountAsync">GetMessageCountAsync</a></td><td> **Obsolete. **
Asynchronously get the number of messages available in the message spool.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageHeaders">GetMessageHeaders(IList(Int32), CancellationToken)</a></td><td>
Get the headers for the messages at the specified indexes.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageHeaders">MailSpool.GetMessageHeaders(IList(Int32), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageHeaders_1">GetMessageHeaders(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Get the headers for the specified messages.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageHeaders_1">MailSpool.GetMessageHeaders(IList(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageHeaders_3">GetMessageHeaders(Int32, CancellationToken)</a></td><td>
Get the headers for the message at the specified index.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageHeaders_3">MailSpool.GetMessageHeaders(Int32, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageHeaders_4">GetMessageHeaders(String, CancellationToken)</a></td><td> **Obsolete. **
Get the headers for the specified message.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageHeaders_4">MailSpool.GetMessageHeaders(String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageHeaders_2">GetMessageHeaders(Int32, Int32, CancellationToken)</a></td><td>
Get the headers of the messages within the specified range.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageHeaders_2">MailSpool.GetMessageHeaders(Int32, Int32, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageHeadersAsync">GetMessageHeadersAsync(IList(Int32), CancellationToken)</a></td><td>
Asynchronously get the headers for the specified messages.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageHeadersAsync_1">GetMessageHeadersAsync(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the headers for the specified messages.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageHeadersAsync_3">GetMessageHeadersAsync(Int32, CancellationToken)</a></td><td>
Asynchronously get the headers for the specified message.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageHeadersAsync_4">GetMessageHeadersAsync(String, CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the headers for the specified message.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageHeadersAsync_2">GetMessageHeadersAsync(Int32, Int32, CancellationToken)</a></td><td>
Get the headers of the messages within the specified range.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessages_1">GetMessages(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Get the messages with the specified UIDs.
 (Overrides <a href="M_MailKit_MailSpool_GetMessages_1">MailSpool.GetMessages(IList(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessages">GetMessages(IList(Int32), CancellationToken, ITransferProgress)</a></td><td>
Get the messages at the specified indexes.
 (Overrides <a href="M_MailKit_MailSpool_GetMessages">MailSpool.GetMessages(IList(Int32), CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessages_2">GetMessages(Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Get the messages within the specified range.
 (Overrides <a href="M_MailKit_MailSpool_GetMessages_2">MailSpool.GetMessages(Int32, Int32, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessagesAsync_1">GetMessagesAsync(IList(String), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the messages with the specified UIDs.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessagesAsync">GetMessagesAsync(IList(Int32), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the messages at the specified indexes.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessagesAsync_2">GetMessagesAsync(Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the messages within the specified range.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageSize">GetMessageSize(Int32, CancellationToken)</a></td><td>
Get the size of the specified message, in bytes.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageSize">MailSpool.GetMessageSize(Int32, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageSize_1">GetMessageSize(String, CancellationToken)</a></td><td> **Obsolete. **
Get the size of the specified message, in bytes.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageSize_1">MailSpool.GetMessageSize(String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageSizeAsync">GetMessageSizeAsync(Int32, CancellationToken)</a></td><td>
Asynchronously get the size of the specified message, in bytes.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageSizeAsync_1">GetMessageSizeAsync(String, CancellationToken)</a></td><td> **Obsolete. **
Asynchronously get the size of the specified message, in bytes.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageSizes">GetMessageSizes</a></td><td>
Get the sizes for all available messages, in bytes.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageSizes">MailSpool.GetMessageSizes(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageSizesAsync">GetMessageSizesAsync</a></td><td>
Asynchronously get the sizes for all available messages, in bytes.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageUid">GetMessageUid</a></td><td>
Get the UID of the message at the specified index.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageUid">MailSpool.GetMessageUid(Int32, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageUidAsync">GetMessageUidAsync</a></td><td>
Asynchronously get the UID of the message at the specified index.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageUids">GetMessageUids</a></td><td>
Get the full list of available message UIDs.
 (Overrides <a href="M_MailKit_MailSpool_GetMessageUids">MailSpool.GetMessageUids(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetMessageUidsAsync">GetMessageUidsAsync</a></td><td>
Get the full list of available message UIDs.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetStream">GetStream</a></td><td>
Get the message or header stream at the specified index.
 (Overrides <a href="M_MailKit_MailSpool_GetStream">MailSpool.GetStream(Int32, Boolean, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetStreamAsync">GetStreamAsync</a></td><td>
Asynchronously get the message or header stream at the specified index.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetStreams">GetStreams(IList(Int32), Boolean, CancellationToken, ITransferProgress)</a></td><td>
Get the message or header streams at the specified indexes.
 (Overrides <a href="M_MailKit_MailSpool_GetStreams">MailSpool.GetStreams(IList(Int32), Boolean, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_GetStreams_1">GetStreams(Int32, Int32, Boolean, CancellationToken, ITransferProgress)</a></td><td>
Get the message or header streams within the specified range.
 (Overrides <a href="M_MailKit_MailSpool_GetStreams_1">MailSpool.GetStreams(Int32, Int32, Boolean, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetStreamsAsync">GetStreamsAsync(IList(Int32), Boolean, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the message or header streams at the specified indexes.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_GetStreamsAsync_1">GetStreamsAsync(Int32, Int32, Boolean, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the message or header streams within the specified range.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_NoOp">NoOp</a></td><td>
Ping the POP3 server to keep the connection alive.
 (Overrides <a href="M_MailKit_MailService_NoOp">MailService.NoOp(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_NoOpAsync">NoOpAsync</a></td><td>
Asynchronously pings the mail server to keep the connection alive.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnAuthenticated">OnAuthenticated</a></td><td>
Raise the authenticated event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnConnected">OnConnected</a></td><td>
Raise the connected event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnDisconnected">OnDisconnected</a></td><td>
Raise the disconnected event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_Reset">Reset</a></td><td>
Reset the state of all messages marked for deletion.
 (Overrides <a href="M_MailKit_MailSpool_Reset">MailSpool.Reset(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailSpool_ResetAsync">ResetAsync</a></td><td>
Asynchronously reset the state of all messages marked for deletion.
 (Inherited from <a href="T_MailKit_MailSpool">MailSpool</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_SetLanguage">SetLanguage</a></td><td>
Set the language used by the POP3 server for error messages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Pop3_Pop3Client_SetLanguageAsync">SetLanguageAsync</a></td><td>
Asynchronously set the language used by the POP3 server for error messages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#pop3client-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Authenticated">Authenticated</a></td><td>
Occurs when the client has been successfully authenticated.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Connected">Connected</a></td><td>
Occurs when the client has been successfully connected.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Disconnected">Disconnected</a></td><td>
Occurs when the client gets disconnected.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr></table>&nbsp;
<a href="#pop3client-class">Back to Top</a>

## Remarks
The Pop3Client class supports both the "pop" and "pops" protocols. The "pop" protocol makes a clear-text connection to the POP3 server and does not use SSL or TLS unless the POP3 server supports the <a href="https://tools.ietf.org/html/rfc2595">STLS</a> extension. The "pops" protocol, however, connects to the POP3 server using an SSL-wrapped connection.

## Examples

**C#**<br />
``` C#
public static void DownloadMessages ()
{
    using (var client = new Pop3Client ()) {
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
<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />