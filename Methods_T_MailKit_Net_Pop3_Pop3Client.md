# Pop3Client Methods
 

The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> type exposes the following members.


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
Releases the unmanaged resources used by the <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> and optionally releases the managed resources.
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
<a href="#pop3client-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />