# ImapClient Class
 

An IMAP client that can be used to retrieve messages from a server.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MailKit_MailService">MailKit.MailService</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_MailStore">MailKit.MailStore</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MailKit.Net.Imap.ImapClient<br />
**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class ImapClient : MailStore
```

The ImapClient type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapClient__ctor">ImapClient()</a></td><td>
Initializes a new instance of the ImapClient class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapClient__ctor_1">ImapClient(IProtocolLogger)</a></td><td>
Initializes a new instance of the ImapClient class.</td></tr></table>&nbsp;
<a href="#imapclient-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_AppendLimit">AppendLimit</a></td><td>
Gets the maximum size of a message that can be appended to a folder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Imap_ImapClient_AuthenticationMechanisms">AuthenticationMechanisms</a></td><td>
Get the authentication mechanisms supported by the IMAP server.
 (Overrides <a href="P_MailKit_MailService_AuthenticationMechanisms">MailService.AuthenticationMechanisms</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Imap_ImapClient_Capabilities">Capabilities</a></td><td>
Get the capabilities supported by the IMAP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_ClientCertificates">ClientCertificates</a></td><td>
Gets or sets the client SSL certificates.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Imap_ImapClient_Inbox">Inbox</a></td><td>
Get the Inbox folder.
 (Overrides <a href="P_MailKit_MailStore_Inbox">MailStore.Inbox</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_InternationalizationLevel">InternationalizationLevel</a></td><td>
Gets the internationalization level supported by the IMAP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_IsAuthenticated">IsAuthenticated</a></td><td>
Get whether or not the client is currently authenticated with the IMAP server.
 (Overrides <a href="P_MailKit_MailService_IsAuthenticated">MailService.IsAuthenticated</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_IsConnected">IsConnected</a></td><td>
Get whether or not the client is currently connected to an IMAP server.
 (Overrides <a href="P_MailKit_MailService_IsConnected">MailService.IsConnected</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_IsIdle">IsIdle</a></td><td>
Get whether or not the client is currently in the IDLE state.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_IsSecure">IsSecure</a></td><td>
Get whether or not the connection is secure (typically via SSL or TLS).
 (Overrides <a href="P_MailKit_MailService_IsSecure">MailService.IsSecure</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_LocalEndPoint">LocalEndPoint</a></td><td>
Get or set the local IP end point to use when connecting to the remote host.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_OtherNamespaces">OtherNamespaces</a></td><td>
Get the other namespaces.
 (Overrides <a href="P_MailKit_MailStore_OtherNamespaces">MailStore.OtherNamespaces</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_PersonalNamespaces">PersonalNamespaces</a></td><td>
Get the personal namespaces.
 (Overrides <a href="P_MailKit_MailStore_PersonalNamespaces">MailStore.PersonalNamespaces</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_Protocol">Protocol</a></td><td>
Get the protocol supported by the message service.
 (Overrides <a href="P_MailKit_MailService_Protocol">MailService.Protocol</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_ProtocolLogger">ProtocolLogger</a></td><td>
Get the protocol logger.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Imap_ImapClient_Rights">Rights</a></td><td>
Get the access rights supported by the IMAP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_MailService_ServerCertificateValidationCallback">ServerCertificateValidationCallback</a></td><td>
Get or sets a callback function to validate the server certificate.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_SharedNamespaces">SharedNamespaces</a></td><td>
Get the shared namespaces.
 (Overrides <a href="P_MailKit_MailStore_SharedNamespaces">MailStore.SharedNamespaces</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailService_SslProtocols">SslProtocols</a></td><td>
Gets or sets the SSL/TLS protocols that the client is allowed to use.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_SupportsQuotas">SupportsQuotas</a></td><td>
Get whether or not the mail store supports quotas.
 (Overrides <a href="P_MailKit_MailStore_SupportsQuotas">MailStore.SupportsQuotas</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the IMAP server.
 (Overrides <a href="P_MailKit_MailService_SyncRoot">MailService.SyncRoot</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_Net_Imap_ImapClient_ThreadingAlgorithms">ThreadingAlgorithms</a></td><td>
Get the threading algorithms supported by the IMAP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapClient_Timeout">Timeout</a></td><td>
Get or set the timeout for network streaming operations, in milliseconds.
 (Overrides <a href="P_MailKit_MailService_Timeout">MailService.Timeout</a>.)</td></tr></table>&nbsp;
<a href="#imapclient-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Authenticate">Authenticate(ICredentials, CancellationToken)</a></td><td>
Authenticates using the supplied credentials.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailService_Authenticate_1">Authenticate(String, String, CancellationToken)</a></td><td>
Authenticates using the specified user name and password.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_Authenticate">Authenticate(Encoding, ICredentials, CancellationToken)</a></td><td>
Authenticate using the supplied credentials.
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
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_Compress">Compress</a></td><td>
Enable compression over the IMAP connection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_CompressAsync">CompressAsync</a></td><td>
Asynchronously enable compression over the IMAP connection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_MailService_Connect_2">Connect(Uri, CancellationToken)</a></td><td>
Establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Connect_1">Connect(String, Int32, Boolean, CancellationToken)</a></td><td>
Establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapClient_Connect_1">Connect(String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Establish a connection to the specified IMAP server.
 (Overrides <a href="M_MailKit_MailService_Connect">MailService.Connect(String, Int32, SecureSocketOptions, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_Connect">Connect(Socket, String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Establish a connection to the specified IMAP or IMAP/S server using the provided socket.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync_2">ConnectAsync(Uri, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync">ConnectAsync(String, Int32, SecureSocketOptions, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_ConnectAsync_1">ConnectAsync(String, Int32, Boolean, CancellationToken)</a></td><td>
Asynchronously establish a connection to the specified mail server.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_CreateImapFolder">CreateImapFolder</a></td><td>
Instantiate a new <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapClient_Disconnect">Disconnect</a></td><td>
Disconnect the service.
 (Overrides <a href="M_MailKit_MailService_Disconnect">MailService.Disconnect(Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_DisconnectAsync">DisconnectAsync</a></td><td>
Asynchronously disconnects the service.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_Dispose">Dispose()</a></td><td>
Releases all resource used by the <a href="T_MailKit_MailService">MailService</a> object.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ImapClient and optionally releases the managed resources.
 (Overrides <a href="M_MailKit_MailService_Dispose_1">MailService.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_EnableQuickResync">EnableQuickResync</a></td><td>
Enable the QRESYNC feature.
 (Overrides <a href="M_MailKit_MailStore_EnableQuickResync">MailStore.EnableQuickResync(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_EnableQuickResyncAsync">EnableQuickResyncAsync</a></td><td>
Asynchronously enable the quick resynchronization feature.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_EnableUTF8">EnableUTF8</a></td><td>
Enable the UTF8=ACCEPT extension.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_EnableUTF8Async">EnableUTF8Async</a></td><td>
Enable the UTF8=ACCEPT extension.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_Finalize">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="T_MailKit_MailService">MailService</a> is reclaimed by garbage collection.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_GetFolder">GetFolder(FolderNamespace)</a></td><td>
Get the folder for the specified namespace.
 (Overrides <a href="M_MailKit_MailStore_GetFolder">MailStore.GetFolder(FolderNamespace)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_GetFolder_1">GetFolder(SpecialFolder)</a></td><td>
Get the specified special folder.
 (Overrides <a href="M_MailKit_MailStore_GetFolder_1">MailStore.GetFolder(SpecialFolder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_GetFolder_2">GetFolder(String, CancellationToken)</a></td><td>
Get the folder for the specified path.
 (Overrides <a href="M_MailKit_MailStore_GetFolder_2">MailStore.GetFolder(String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_GetFolderAsync">GetFolderAsync</a></td><td>
Asynchronously get the folder for the specified path.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_GetFolders_1">GetFolders(FolderNamespace, Boolean, CancellationToken)</a></td><td>
Get all of the folders within the specified namespace.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_GetFolders">GetFolders(FolderNamespace, StatusItems, Boolean, CancellationToken)</a></td><td>
Get all of the folders within the specified namespace.
 (Overrides <a href="M_MailKit_MailStore_GetFolders">MailStore.GetFolders(FolderNamespace, StatusItems, Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_GetFoldersAsync_1">GetFoldersAsync(FolderNamespace, Boolean, CancellationToken)</a></td><td>
Asynchronously get all of the folders within the specified namespace.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_GetFoldersAsync">GetFoldersAsync(FolderNamespace, StatusItems, Boolean, CancellationToken)</a></td><td>
Asynchronously get all of the folders within the specified namespace.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_GetMetadata_2">GetMetadata(IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Gets the specified metadata.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_GetMetadata_1">GetMetadata(MetadataTag, CancellationToken)</a></td><td>
Gets the specified metadata.
 (Overrides <a href="M_MailKit_MailStore_GetMetadata_1">MailStore.GetMetadata(MetadataTag, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_GetMetadata">GetMetadata(MetadataOptions, IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Gets the specified metadata.
 (Overrides <a href="M_MailKit_MailStore_GetMetadata">MailStore.GetMetadata(MetadataOptions, IEnumerable(MetadataTag), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_GetMetadataAsync_1">GetMetadataAsync(MetadataTag, CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_GetMetadataAsync_2">GetMetadataAsync(IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_GetMetadataAsync">GetMetadataAsync(MetadataOptions, IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapClient_Identify">Identify</a></td><td>
Identify the client implementation to the server and obtain the server implementation details.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_IdentifyAsync">IdentifyAsync</a></td><td>
Asynchronously identify the client implementation to the server and obtain the server implementation details.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapClient_Idle">Idle</a></td><td>
Toggle the ImapClient into the IDLE state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_IdleAsync">IdleAsync</a></td><td>
Asynchronously toggle the ImapClient into the IDLE state.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapClient_NoOp">NoOp</a></td><td>
Ping the IMAP server to keep the connection alive.
 (Overrides <a href="M_MailKit_MailService_NoOp">MailService.NoOp(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailService_NoOpAsync">NoOpAsync</a></td><td>
Asynchronously pings the mail server to keep the connection alive.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailStore_OnAlert">OnAlert</a></td><td>
Raise the alert event.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnAuthenticated">OnAuthenticated</a></td><td>
Raise the authenticated event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnConnected">OnConnected</a></td><td>
Raise the connected event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailService_OnDisconnected">OnDisconnected</a></td><td>
Raise the disconnected event.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapClient_SetMetadata">SetMetadata</a></td><td>
Sets the specified metadata.
 (Overrides <a href="M_MailKit_MailStore_SetMetadata">MailStore.SetMetadata(MetadataCollection, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailStore_SetMetadataAsync">SetMetadataAsync</a></td><td>
Asynchronously sets the specified metadata.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#imapclient-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailStore_Alert">Alert</a></td><td>
Occurs when a remote message store receives an alert message from the server.
 (Inherited from <a href="T_MailKit_MailStore">MailStore</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Authenticated">Authenticated</a></td><td>
Occurs when the client has been successfully authenticated.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Connected">Connected</a></td><td>
Occurs when the client has been successfully connected.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailService_Disconnected">Disconnected</a></td><td>
Occurs when the client gets disconnected.
 (Inherited from <a href="T_MailKit_MailService">MailService</a>.)</td></tr></table>&nbsp;
<a href="#imapclient-class">Back to Top</a>

## Remarks
The ImapClient class supports both the "imap" and "imaps" protocols. The "imap" protocol makes a clear-text connection to the IMAP server and does not use SSL or TLS unless the IMAP server supports the <a href="https://tools.ietf.org/html/rfc3501#section-6.2.1">STARTTLS</a> extension. The "imaps" protocol, however, connects to the IMAP server using an SSL-wrapped connection.

## Examples

**C#**<br />
``` C#
public static void DownloadMessages ()
{
    using (var client = new ImapClient ()) {
        client.Connect ("imap.gmail.com", 993, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Inbox.Open (FolderAccess.ReadOnly);

        var uids = client.Inbox.Search (SearchQuery.All);

        foreach (var uid in uids) {
            var message = client.Inbox.GetMessage (uid);

            // write the message to a file
            message.WriteTo (string.Format ("{0}.eml", uid));
        }

        client.Disconnect (true);
    }
}
```


## Examples

**C#**<br />
``` C#
public static void DownloadBodyParts ()
{
    using (var client = new ImapClient ()) {
        client.Connect ("imap.gmail.com", 993, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Inbox.Open (FolderAccess.ReadOnly);

        // search for messages where the Subject header contains either "MimeKit" or "MailKit"
        var query = SearchQuery.SubjectContains ("MimeKit").Or (SearchQuery.SubjectContains ("MailKit"));
        var uids = client.Inbox.Search (query);

        // fetch summary information for the search results (we will want the UID and the BODYSTRUCTURE
        // of each message so that we can extract the text body and the attachments)
        var items = client.Inbox.Fetch (uids, MessageSummaryItems.UniqueId | MessageSummaryItems.BodyStructure);

        foreach (var item in items) {
            // determine a directory to save stuff in
            var directory = Path.Combine (baseDirectory, item.UniqueId.ToString ());

            // create the directory
            Directory.CreateDirectory (directory);

            // IMessageSummary.TextBody is a convenience property that finds the 'text/plain' body part for us
            var bodyPart = item.TextBody;

            // download the 'text/plain' body part
            var body = (TextPart) client.Inbox.GetBodyPart (item.UniqueId, bodyPart);

            // TextPart.Text is a convenience property that decodes the content and converts the result to
            // a string for us
            var text = body.Text;

            File.WriteAllText (Path.Combine (directory, "body.txt"), text);

            // now iterate over all of the attachments and save them to disk
            foreach (var attachment in item.Attachments) {
                // download the attachment just like we did with the body
                var entity = client.Inbox.GetBodyPart (item.UniqueId, attachment);

                // attachments can be either message/rfc822 parts or regular MIME parts
                if (entity is MessagePart) {
                    var rfc822 = (MessagePart) entity;

                    var path = Path.Combine (directory, attachment.PartSpecifier + ".eml");

                    rfc822.Message.WriteTo (path);
                } else {
                    var part = (MimePart) entity;

                    // note: it's possible for this to be null, but most will specify a filename
                    var fileName = part.FileName;

                    var path = Path.Combine (directory, fileName);

                    // decode and save the content to a file
                    using (var stream = File.Create (path))
                        part.ContentObject.DecodeTo (stream);
                }
            }
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />