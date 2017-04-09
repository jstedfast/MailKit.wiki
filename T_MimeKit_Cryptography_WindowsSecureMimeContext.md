# WindowsSecureMimeContext Class
 

An S/MIME cryptography context that uses Windows' <a href="http://msdn2.microsoft.com/en-us/library/d228271e" target="_blank">X509Store</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_CryptographyContext">MimeKit.Cryptography.CryptographyContext</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_SecureMimeContext">MimeKit.Cryptography.SecureMimeContext</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Cryptography.WindowsSecureMimeContext<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class WindowsSecureMimeContext : SecureMimeContext
```

The WindowsSecureMimeContext type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext__ctor">WindowsSecureMimeContext()</a></td><td>
Initializes a new instance of the WindowsSecureMimeContext class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext__ctor_1">WindowsSecureMimeContext(StoreLocation)</a></td><td>
Initializes a new instance of the WindowsSecureMimeContext class.</td></tr></table>&nbsp;
<a href="#windowssecuremimecontext-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_EnabledEncryptionAlgorithms">EnabledEncryptionAlgorithms</a></td><td>
Gets the enabled encryption algorithms in ranked order.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_EncryptionAlgorithmRank">EncryptionAlgorithmRank</a></td><td>
Gets the preferred rank order for the encryption algorithms; from the strongest to the weakest.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_EncryptionProtocol">EncryptionProtocol</a></td><td>
Gets the encryption protocol.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_KeyExchangeProtocol">KeyExchangeProtocol</a></td><td>
Gets the key exchange protocol.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeContext_SignatureProtocol">SignatureProtocol</a></td><td>
Gets the signature protocol.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_WindowsSecureMimeContext_StoreLocation">StoreLocation</a></td><td>
Gets the X.509 store location.</td></tr></table>&nbsp;
<a href="#windowssecuremimecontext-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Compress">Compress</a></td><td>
Compresses the specified stream.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Decompress">Decompress</a></td><td>
Decompress the specified stream.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_DecompressTo">DecompressTo</a></td><td>
Decompress the specified stream to an output stream.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_Decrypt">Decrypt</a></td><td>
Decrypt the encrypted data.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_Decrypt">SecureMimeContext.Decrypt(Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_DecryptTo">DecryptTo</a></td><td>
Decrypts the specified encryptedData to an output stream.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Disable">Disable</a></td><td>
Disables the encryption algorithm.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Dispose">Dispose()</a></td><td>
Releases all resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> object.
 (Inherited from <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> and optionally releases the managed resources.
 (Inherited from <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Enable">Enable</a></td><td>
Enables the encryption algorithm.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_EncapsulatedSign">EncapsulatedSign(CmsSigner, Stream)</a></td><td>
Cryptographically signs and encapsulates the content using the specified signer.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_EncapsulatedSign">EncapsulatedSign(MailboxAddress, DigestAlgorithm, Stream)</a></td><td>
Sign and encapsulate the content using the specified signer.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_EncapsulatedSign_1">SecureMimeContext.EncapsulatedSign(MailboxAddress, DigestAlgorithm, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Encrypt">Encrypt(CmsRecipientCollection, Stream)</a></td><td>
Encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Encrypt_1">Encrypt(IEnumerable(MailboxAddress), Stream)</a></td><td>
Encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Export">Export</a></td><td>
Exports the certificates for the specified mailboxes.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_GetCertificate">GetCertificate</a></td><td>
Gets the X.509 certificate based on the selector.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_GetCertificate">SecureMimeContext.GetCertificate(IX509Selector)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_GetCertificateRevocationLists">GetCertificateRevocationLists</a></td><td>
Gets the certificate revocation lists.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_GetCertificateRevocationLists">SecureMimeContext.GetCertificateRevocationLists()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_GetCmsRecipient">GetCmsRecipient</a></td><td>
Gets the X.509 certificate associated with the <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_GetCmsRecipient">SecureMimeContext.GetCmsRecipient(MailboxAddress)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetCmsRecipients">GetCmsRecipients</a></td><td>
Gets a collection of CmsRecipients for the specified mailboxes.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_GetCmsSigner">GetCmsSigner</a></td><td>
Gets the cms signer for the specified <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_GetCmsSigner">SecureMimeContext.GetCmsSigner(MailboxAddress, DigestAlgorithm)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetDigestAlgorithm">GetDigestAlgorithm</a></td><td>
Gets the digest algorithm from the micalg parameter value in a multipart/signed part.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetDigestAlgorithmName">GetDigestAlgorithmName</a></td><td>
Gets the string name of the digest algorithm for use with the micalg parameter of a multipart/signed part.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetDigitalSignatures">GetDigitalSignatures</a></td><td>
Gets the list of digital signatures.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_GetIntermediateCertificates">GetIntermediateCertificates</a></td><td>
Gets the intermediate certificates.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_GetIntermediateCertificates">SecureMimeContext.GetIntermediateCertificates()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_GetPreferredEncryptionAlgorithm">GetPreferredEncryptionAlgorithm</a></td><td>
Gets the preferred encryption algorithm to use for encrypting to the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_GetPrivateKey">GetPrivateKey</a></td><td>
Gets the private key based on the provided selector.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_GetPrivateKey">SecureMimeContext.GetPrivateKey(IX509Selector)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_GetTrustedAnchors">GetTrustedAnchors</a></td><td>
Gets the trusted anchors.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_GetTrustedAnchors">SecureMimeContext.GetTrustedAnchors()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Import_2">Import(Stream)</a></td><td>
Imports certificates (as from a certs-only application/pkcs-mime part) from the specified stream.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_Import">Import(X509Certificate)</a></td><td>
Import the specified certificate.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_Import">SecureMimeContext.Import(X509Certificate)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_Import_1">Import(X509Crl)</a></td><td>
Import the specified certificate revocation list.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_Import_1">SecureMimeContext.Import(X509Crl)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_Import_2">Import(Stream, String)</a></td><td>
Imports certificates and keys from a pkcs12-encoded stream.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_Import_3">SecureMimeContext.Import(Stream, String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_IsEnabled">IsEnabled</a></td><td>
Checks whether the specified encryption algorithm is enabled.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Sign">Sign(CmsSigner, Stream)</a></td><td>
Cryptographically signs the content using the specified signer.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_Sign">Sign(MailboxAddress, DigestAlgorithm, Stream)</a></td><td>
Sign the content using the specified signer.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_Sign_1">SecureMimeContext.Sign(MailboxAddress, DigestAlgorithm, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Supports">Supports</a></td><td>
Checks whether or not the specified protocol is supported by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_WindowsSecureMimeContext_UpdateSecureMimeCapabilities">UpdateSecureMimeCapabilities</a></td><td>
Updates the known S/MIME capabilities of the client used by the recipient that owns the specified certificate.
 (Overrides <a href="M_MimeKit_Cryptography_SecureMimeContext_UpdateSecureMimeCapabilities">SecureMimeContext.UpdateSecureMimeCapabilities(X509Certificate, EncryptionAlgorithm[], DateTime)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Verify">Verify(Stream, DigitalSignatureCollection)</a></td><td>
Verify the digital signatures of the specified signed data and extract the original content.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Verify_1">Verify(Stream, MimeEntity)</a></td><td>
Verify the digital signatures of the specified signed data and extract the original content.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeContext_Verify_2">Verify(Stream, Stream)</a></td><td>
Verify the specified content using the detached signature data.
 (Inherited from <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.)</td></tr></table>&nbsp;
<a href="#windowssecuremimecontext-class">Back to Top</a>

## Remarks
An S/MIME cryptography context that uses Windows' <a href="http://msdn2.microsoft.com/en-us/library/d228271e" target="_blank">X509Store</a>.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />