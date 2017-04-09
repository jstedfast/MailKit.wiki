# MimeMessage Methods
 

The <a href="T_MimeKit_MimeMessage">MimeMessage</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Accept">Accept</a></td><td>
Dispatches to the specific visit method for this MIME message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_CreateFromMailMessage">CreateFromMailMessage</a></td><td>
Creates a new <a href="T_MimeKit_MimeMessage">MimeMessage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">MailMessage</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Encrypt">Encrypt</a></td><td>
Encrypt the message to the sender and all of the recipients using the specified cryptography context.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_GetTextBody">GetTextBody</a></td><td>
Gets the text body in the specified format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_4">Load(Stream, CancellationToken)</a></td><td>
Load a <a href="T_MimeKit_MimeMessage">MimeMessage</a> from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_5">Load(String, CancellationToken)</a></td><td>
Load a <a href="T_MimeKit_MimeMessage">MimeMessage</a> from the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_3">Load(Stream, Boolean, CancellationToken)</a></td><td>
Load a <a href="T_MimeKit_MimeMessage">MimeMessage</a> from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_1">Load(ParserOptions, Stream, CancellationToken)</a></td><td>
Load a <a href="T_MimeKit_MimeMessage">MimeMessage</a> from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_2">Load(ParserOptions, String, CancellationToken)</a></td><td>
Load a <a href="T_MimeKit_MimeMessage">MimeMessage</a> from the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load">Load(ParserOptions, Stream, Boolean, CancellationToken)</a></td><td>
Load a <a href="T_MimeKit_MimeMessage">MimeMessage</a> from the specified stream.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Prepare">Prepare</a></td><td>
Prepare the message for transport using the specified encoding constraints.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Sign">Sign(CryptographyContext)</a></td><td>
Sign the message using the specified cryptography context and the SHA-1 digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Sign_1">Sign(CryptographyContext, DigestAlgorithm)</a></td><td>
Sign the message using the specified cryptography context and digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Sign_2">Sign(DkimSigner, IList(HeaderId), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)</a></td><td>
Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Sign_3">Sign(DkimSigner, IList(String), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)</a></td><td>
Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Sign_4">Sign(FormatOptions, DkimSigner, IList(HeaderId), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)</a></td><td>
Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Sign_5">Sign(FormatOptions, DkimSigner, IList(String), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)</a></td><td>
Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_SignAndEncrypt">SignAndEncrypt(CryptographyContext)</a></td><td>
Sign and encrypt the message to the sender and all of the recipients using the specified cryptography context and the SHA-1 digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_SignAndEncrypt_1">SignAndEncrypt(CryptographyContext, DigestAlgorithm)</a></td><td>
Sign and encrypt the message to the sender and all of the recipients using the specified cryptography context and the specified digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MimeKit_MimeMessage">MimeMessage</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Verify_1">Verify(Header, IDkimPublicKeyLocator, CancellationToken)</a></td><td>
Verify the specified DKIM-Signature header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Verify">Verify(FormatOptions, Header, IDkimPublicKeyLocator, CancellationToken)</a></td><td>
Verify the specified DKIM-Signature header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_WriteTo_2">WriteTo(Stream, CancellationToken)</a></td><td>
Writes the message to the specified output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_WriteTo_3">WriteTo(String, CancellationToken)</a></td><td>
Writes the message to the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_WriteTo">WriteTo(FormatOptions, Stream, CancellationToken)</a></td><td>
Writes the message to the specified output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_WriteTo_1">WriteTo(FormatOptions, String, CancellationToken)</a></td><td>
Writes the message to the specified file.</td></tr></table>&nbsp;
<a href="#mimemessage-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />