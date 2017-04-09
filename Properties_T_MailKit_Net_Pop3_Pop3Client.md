# Pop3Client Properties
 

The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> type exposes the following members.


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
Gets whether or not the <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> supports referencing messages by UIDs.
 (Overrides <a href="P_MailKit_MailSpool_SupportsUids">MailSpool.SupportsUids</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the POP3 server.
 (Overrides <a href="P_MailKit_MailService_SyncRoot">MailService.SyncRoot</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Pop3_Pop3Client_Timeout">Timeout</a></td><td>
Gets or sets the timeout for network streaming operations, in milliseconds.
 (Overrides <a href="P_MailKit_MailService_Timeout">MailService.Timeout</a>.)</td></tr></table>&nbsp;
<a href="#pop3client-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />