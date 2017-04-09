# SecureMimeContext Class
 

A Secure MIME (S/MIME) cryptography context.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_CryptographyContext">MimeKit.Cryptography.CryptographyContext</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Cryptography.SecureMimeContext<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">MimeKit.Cryptography.DefaultSecureMimeContext</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_TemporarySecureMimeContext">MimeKit.Cryptography.TemporarySecureMimeContext</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_WindowsSecureMimeContext">MimeKit.Cryptography.WindowsSecureMimeContext</a><br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract class SecureMimeContext : CryptographyContext
```

The SecureMimeContext type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext__ctor">SecureMimeContext</a></td><td>
Initializes a new instance of the SecureMimeContext class.</td></tr></table>&nbsp;
<a href="#securemimecontext-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_EnabledEncryptionAlgorithms">EnabledEncryptionAlgorithms</a></td><td>
Gets the enabled encryption algorithms in ranked order.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_EncryptionAlgorithmRank">EncryptionAlgorithmRank</a></td><td>
Gets the preferred rank order for the encryption algorithms; from the strongest to the weakest.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_EncryptionProtocol">EncryptionProtocol</a></td><td>
Gets the encryption protocol.
 (Overrides <a href="P_MimeKit_Cryptography_CryptographyContext_EncryptionProtocol">CryptographyContext.EncryptionProtocol</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_KeyExchangeProtocol">KeyExchangeProtocol</a></td><td>
Gets the key exchange protocol.
 (Overrides <a href="P_MimeKit_Cryptography_CryptographyContext_KeyExchangeProtocol">CryptographyContext.KeyExchangeProtocol</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_SignatureProtocol">SignatureProtocol</a></td><td>
Gets the signature protocol.
 (Overrides <a href="P_MimeKit_Cryptography_CryptographyContext_SignatureProtocol">CryptographyContext.SignatureProtocol</a>.)</td></tr></table>&nbsp;
<a href="#securemimecontext-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Compress">Compress</a></td><td>
Compresses the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Decompress">Decompress</a></td><td>
Decompress the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_DecompressTo">DecompressTo</a></td><td>
Decompress the specified stream to an output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Decrypt">Decrypt</a></td><td>
Decrypts the specified encryptedData.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_Decrypt">CryptographyContext.Decrypt(Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_DecryptTo">DecryptTo</a></td><td>
Decrypts the specified encryptedData to an output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Disable">Disable</a></td><td>
Disables the encryption algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Dispose">Dispose()</a></td><td>
Releases all resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> object.
 (Inherited from <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> and optionally releases the managed resources.
 (Inherited from <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Enable">Enable</a></td><td>
Enables the encryption algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_EncapsulatedSign">EncapsulatedSign(CmsSigner, Stream)</a></td><td>
Cryptographically signs and encapsulates the content using the specified signer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_EncapsulatedSign_1">EncapsulatedSign(MailboxAddress, DigestAlgorithm, Stream)</a></td><td>
Cryptographically signs and encapsulates the content using the specified signer and digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Encrypt">Encrypt(CmsRecipientCollection, Stream)</a></td><td>
Encrypts the specified content for the specified recipients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Encrypt_1">Encrypt(IEnumerable(MailboxAddress), Stream)</a></td><td>
Encrypts the specified content for the specified recipients.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_Encrypt">CryptographyContext.Encrypt(IEnumerable(MailboxAddress), Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Export">Export</a></td><td>
Exports the certificates for the specified mailboxes.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_Export">CryptographyContext.Export(IEnumerable(MailboxAddress))</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetCertificate">GetCertificate</a></td><td>
Gets the X.509 certificate matching the specified selector.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetCertificateRevocationLists">GetCertificateRevocationLists</a></td><td>
Gets the certificate revocation lists.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetCmsRecipient">GetCmsRecipient</a></td><td>
Gets the <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a> for the specified mailbox.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetCmsRecipients">GetCmsRecipients</a></td><td>
Gets a collection of CmsRecipients for the specified mailboxes.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetCmsSigner">GetCmsSigner</a></td><td>
Gets the <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a> for the specified mailbox.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetDigestAlgorithm">GetDigestAlgorithm</a></td><td>
Gets the digest algorithm from the micalg parameter value in a multipart/signed part.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_GetDigestAlgorithm">CryptographyContext.GetDigestAlgorithm(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetDigestAlgorithmName">GetDigestAlgorithmName</a></td><td>
Gets the string name of the digest algorithm for use with the micalg parameter of a multipart/signed part.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_GetDigestAlgorithmName">CryptographyContext.GetDigestAlgorithmName(DigestAlgorithm)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetDigestOid">GetDigestOid</a></td><td>
Gets the OID for the digest algorithm.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetDigitalSignatures">GetDigitalSignatures</a></td><td>
Gets the list of digital signatures.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetIntermediateCertificates">GetIntermediateCertificates</a></td><td>
Gets the intermediate certificates.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetPreferredEncryptionAlgorithm">GetPreferredEncryptionAlgorithm</a></td><td>
Gets the preferred encryption algorithm to use for encrypting to the specified recipients.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetPrivateKey">GetPrivateKey</a></td><td>
Gets the private key for the certificate matching the specified selector.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetTrustedAnchors">GetTrustedAnchors</a></td><td>
Gets the trusted anchors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Import">Import(X509Certificate)</a></td><td>
Imports the specified certificate.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Import_1">Import(X509Crl)</a></td><td>
Imports the specified certificate revocation list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Import_2">Import(Stream)</a></td><td>
Imports certificates (as from a certs-only application/pkcs-mime part) from the specified stream.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_Import">CryptographyContext.Import(Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Import_3">Import(Stream, String)</a></td><td>
Imports certificates and keys from a pkcs12-encoded stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_IsEnabled">IsEnabled</a></td><td>
Checks whether the specified encryption algorithm is enabled.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Sign">Sign(CmsSigner, Stream)</a></td><td>
Cryptographically signs the content using the specified signer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Sign_1">Sign(MailboxAddress, DigestAlgorithm, Stream)</a></td><td>
Cryptographically signs the content using the specified signer and digest algorithm.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_Sign">CryptographyContext.Sign(MailboxAddress, DigestAlgorithm, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Supports">Supports</a></td><td>
Checks whether or not the specified protocol is supported by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_Supports">CryptographyContext.Supports(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_TryGetEncryptionAlgorithm">TryGetEncryptionAlgorithm</a></td><td>
Attempts to map a AlgorithmIdentifier to a <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">EncryptionAlgorithm</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_UpdateSecureMimeCapabilities">UpdateSecureMimeCapabilities</a></td><td>
Updates the known S/MIME capabilities of the client used by the recipient that owns the specified certificate.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Verify">Verify(Stream, DigitalSignatureCollection)</a></td><td>
Verify the digital signatures of the specified signed data and extract the original content.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Verify_1">Verify(Stream, MimeEntity)</a></td><td>
Verify the digital signatures of the specified signed data and extract the original content.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Verify_2">Verify(Stream, Stream)</a></td><td>
Verify the specified content using the detached signature data.
 (Overrides <a href="M_MimeKit_Cryptography_CryptographyContext_Verify">CryptographyContext.Verify(Stream, Stream)</a>.)</td></tr></table>&nbsp;
<a href="#securemimecontext-class">Back to Top</a>

## Remarks
Generally speaking, applications should not use a SecureMimeContext directly, but rather via higher level APIs such as <a href="T_MimeKit_Cryptography_MultipartSigned">MultipartSigned</a> and <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a>.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />