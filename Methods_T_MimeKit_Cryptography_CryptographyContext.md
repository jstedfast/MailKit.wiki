# CryptographyContext Methods
 

The <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Create">Create</a></td><td>
Creates a new <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> for the specified protocol.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Decrypt">Decrypt</a></td><td>
Decrypts the specified encryptedData.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Dispose">Dispose()</a></td><td>
Releases all resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Encrypt">Encrypt</a></td><td>
Encrypts the specified content for the specified recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Export">Export</a></td><td>
Exports the keys for the specified mailboxes.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_GetDigestAlgorithm">GetDigestAlgorithm</a></td><td>
Gets the digest algorithm from the micalg parameter value in a multipart/signed part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_GetDigestAlgorithmName">GetDigestAlgorithmName</a></td><td>
Gets the string name of the digest algorithm for use with the micalg parameter of a multipart/signed part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Import">Import</a></td><td>
Imports the public certificates or keys from the specified stream.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Register_2">Register(Type)</a></td><td>
Registers a default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> or <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Register">Register(Func(OpenPgpContext))</a></td><td>
Registers a default <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a> factory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Register_1">Register(Func(SecureMimeContext))</a></td><td>
Registers a default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> factory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Sign">Sign</a></td><td>
Cryptographically signs the content.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Supports">Supports</a></td><td>
Checks whether or not the specified protocol is supported by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Verify">Verify</a></td><td>
Verifies the specified content using the detached signatureData.</td></tr></table>&nbsp;
<a href="#cryptographycontext-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />