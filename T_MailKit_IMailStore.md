# IMailStore Interface
 

An interface for retreiving messages from a message store such as IMAP.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public interface IMailStore : IMailService, 
	IDisposable
```

The IMailStore type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_AuthenticationMechanisms">AuthenticationMechanisms</a></td><td>
Get the authentication mechanisms supported by the message service.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_ClientCertificates">ClientCertificates</a></td><td>
Get or set the client SSL certificates.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailStore_Inbox">Inbox</a></td><td>
Get the Inbox folder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsAuthenticated">IsAuthenticated</a></td><td>
Get whether or not the client is currently authenticated with the mail server.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsConnected">IsConnected</a></td><td>
Get whether or not the service is currently connected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_IsSecure">IsSecure</a></td><td>
Get whether or not the connection is secure (typically via SSL or TLS).
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_LocalEndPoint">LocalEndPoint</a></td><td>
Get or set the local IP end point to use when connecting to the remote host.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailStore_OtherNamespaces">OtherNamespaces</a></td><td>
Get the other namespaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailStore_PersonalNamespaces">PersonalNamespaces</a></td><td>
Get the personal namespaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_IMailService_ServerCertificateValidationCallback">ServerCertificateValidationCallback</a></td><td>
Get or sets a callback function to validate the server certificate.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailStore_SharedNamespaces">SharedNamespaces</a></td><td>
Get the shared namespaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailStore_SupportsQuotas">SupportsQuotas</a></td><td>
Get whether or not the mail store supports quotas.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the folder.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMailService_Timeout">Timeout</a></td><td>
Get or set the timeout for network streaming operations, in milliseconds.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr></table>&nbsp;
<a href="#imailstore-interface">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_EnableQuickResync">EnableQuickResync</a></td><td>
Enable the quick resynchronization feature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_EnableQuickResyncAsync">EnableQuickResyncAsync</a></td><td>
Asynchronously enable the quick resynchronization feature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetFolder">GetFolder(FolderNamespace)</a></td><td>
Get the folder for the specified namespace.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetFolder_1">GetFolder(SpecialFolder)</a></td><td>
Get the specified special folder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetFolder_2">GetFolder(String, CancellationToken)</a></td><td>
Get the folder for the specified path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetFolderAsync">GetFolderAsync</a></td><td>
Asynchronously get the folder for the specified path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetFolders_1">GetFolders(FolderNamespace, Boolean, CancellationToken)</a></td><td>
Get all of the folders within the specified namespace.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetFolders">GetFolders(FolderNamespace, StatusItems, Boolean, CancellationToken)</a></td><td>
Get all of the folders within the specified namespace.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetFoldersAsync_1">GetFoldersAsync(FolderNamespace, Boolean, CancellationToken)</a></td><td>
Asynchronously get all of the folders within the specified namespace.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetFoldersAsync">GetFoldersAsync(FolderNamespace, StatusItems, Boolean, CancellationToken)</a></td><td>
Asynchronously get all of the folders within the specified namespace.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetMetadata_1">GetMetadata(MetadataTag, CancellationToken)</a></td><td>
Gets the specified metadata.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetMetadata_2">GetMetadata(IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Gets the specified metadata.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetMetadata">GetMetadata(MetadataOptions, IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Gets the specified metadata.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetMetadataAsync_1">GetMetadataAsync(MetadataTag, CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetMetadataAsync_2">GetMetadataAsync(IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_GetMetadataAsync">GetMetadataAsync(MetadataOptions, IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_NoOp">NoOp</a></td><td>
Ping the message service to keep the connection alive.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailService_NoOpAsync">NoOpAsync</a></td><td>
Asynchronously ping the mail server to keep the connection alive.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_SetMetadata">SetMetadata</a></td><td>
Sets the specified metadata.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_IMailStore_SetMetadataAsync">SetMetadataAsync</a></td><td>
Asynchronously sets the specified metadata.</td></tr></table>&nbsp;
<a href="#imailstore-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailStore_Alert">Alert</a></td><td>
Occurs when a remote message store receives an alert message from the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Authenticated">Authenticated</a></td><td>
Occurs when the client has been successfully authenticated.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Connected">Connected</a></td><td>
Occurs when the client has been successfully connected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_IMailService_Disconnected">Disconnected</a></td><td>
Occurs when the client has been disconnected.
 (Inherited from <a href="T_MailKit_IMailService">IMailService</a>.)</td></tr></table>&nbsp;
<a href="#imailstore-interface">Back to Top</a>

## Remarks
Implemented by <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a>.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />