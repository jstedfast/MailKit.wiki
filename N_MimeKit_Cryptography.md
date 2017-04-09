# MimeKit.Cryptography Namespace
 

The <b>MimeKit.Cryptography</b> namespace provides classes that are necessary for dealing with PGP, S/MIME, and other cryptographic services.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_ApplicationPgpEncrypted">ApplicationPgpEncrypted</a></td><td>
A MIME part with a Content-Type of application/pgp-encrypted.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_ApplicationPgpSignature">ApplicationPgpSignature</a></td><td>
A MIME part with a Content-Type of application/pgp-signature.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a></td><td>
An S/MIME part with a Content-Type of application/pkcs7-mime.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_ApplicationPkcs7Signature">ApplicationPkcs7Signature</a></td><td>
An S/MIME part with a Content-Type of application/pkcs7-signature.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>
An exception that is thrown when a certificate could not be found for a specified mailbox.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a></td><td>
An S/MIME recipient.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_CmsRecipientCollection">CmsRecipientCollection</a></td><td>
A collection of <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a> objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a></td><td>
An S/MIME signer.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a></td><td>
An abstract cryptography context.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">DefaultSecureMimeContext</a></td><td>
A default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> implementation that uses an SQLite database as a certificate and private key store.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_DigitalSignatureCollection">DigitalSignatureCollection</a></td><td>
A collection of digital signatures.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_DigitalSignatureVerifyException">DigitalSignatureVerifyException</a></td><td>
An exception that is thrown when an error occurrs in <a href="M_MimeKit_Cryptography_IDigitalSignature_Verify">Verify()</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_DkimSigner">DkimSigner</a></td><td>
A DKIM signer.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_GnuPGContext">GnuPGContext</a></td><td>
A <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a> that uses the GnuPG keyrings.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_MultipartEncrypted">MultipartEncrypted</a></td><td>
A multipart MIME part with a ContentType of multipart/encrypted containing an encrypted MIME part.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_MultipartSigned">MultipartSigned</a></td><td>
A signed multipart, as used by both S/MIME and PGP/MIME protocols.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_NpgsqlCertificateDatabase">NpgsqlCertificateDatabase</a></td><td>
An X.509 certificate database built on PostgreSQL.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a></td><td>
An abstract OpenPGP cryptography context which can be used for PGP/MIME.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_OpenPgpDigitalCertificate">OpenPgpDigitalCertificate</a></td><td>
An OpenPGP digital certificate.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_OpenPgpDigitalSignature">OpenPgpDigitalSignature</a></td><td>
An OpenPGP digital signature.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_PrivateKeyNotFoundException">PrivateKeyNotFoundException</a></td><td>
An exception that is thrown when a private key could not be found for a specified mailbox or key id.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_PublicKeyNotFoundException">PublicKeyNotFoundException</a></td><td>
An exception that is thrown when a public key could not be found for a specified mailbox.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress</a></td><td>
A secure mailbox address which includes a fingerprint for a certificate.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a></td><td>
A Secure MIME (S/MIME) cryptography context.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_SecureMimeDigitalCertificate">SecureMimeDigitalCertificate</a></td><td>
An S/MIME digital certificate.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_SecureMimeDigitalSignature">SecureMimeDigitalSignature</a></td><td>
An S/MIME digital signature.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a></td><td>
An abstract X.509 certificate database built on generic SQL storage.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_SqliteCertificateDatabase">SqliteCertificateDatabase</a></td><td>
An X.509 certificate database built on SQLite.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_TemporarySecureMimeContext">TemporarySecureMimeContext</a></td><td>
An S/MIME context that does not persist certificates, private keys or CRLs.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_WindowsSecureMimeContext">WindowsSecureMimeContext</a></td><td>
An S/MIME cryptography context that uses Windows' <a href="http://msdn2.microsoft.com/en-us/library/d228271e" target="_blank">X509Store</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_X509CertificateChain">X509CertificateChain</a></td><td>
An X.509 certificate chain.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a></td><td>
An X.509 certificate database.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_X509CertificateExtensions">X509CertificateExtensions</a></td><td>
X509Certificate extension methods.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_X509CertificateRecord">X509CertificateRecord</a></td><td>
An X.509 certificate record.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_X509CertificateStore">X509CertificateStore</a></td><td>
A store for X.509 certificates and keys.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_Cryptography_X509CrlRecord">X509CrlRecord</a></td><td>
An X.509 certificate revocation list (CRL) record.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_MimeKit_Cryptography_IDigitalCertificate">IDigitalCertificate</a></td><td>
An interface for a digital certificate.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_MimeKit_Cryptography_IDigitalSignature">IDigitalSignature</a></td><td>
An interface for a digital signature.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_MimeKit_Cryptography_IDkimPublicKeyLocator">IDkimPublicKeyLocator</a></td><td>
An interface for a service which locates and retrieves DKIM public keys (probably via DNS).</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_MimeKit_Cryptography_IX509CertificateDatabase">IX509CertificateDatabase</a></td><td>
An interface for an X.509 Certificate database.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a></td><td>
A digest algorithm.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_DkimCanonicalizationAlgorithm">DkimCanonicalizationAlgorithm</a></td><td>
A DKIM canonicalization algorithm.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_DkimSignatureAlgorithm">DkimSignatureAlgorithm</a></td><td>
A DKIM signature algorithm.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_EncryptionAlgorithm">EncryptionAlgorithm</a></td><td>
Encryption algorithms supported by S/MIME and OpenPGP.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_PublicKeyAlgorithm">PublicKeyAlgorithm</a></td><td>
An enumeration of public key algorithms.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_SecureMimeType">SecureMimeType</a></td><td>
The type of S/MIME data that an application/pkcs7-mime part contains.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_SubjectIdentifierType">SubjectIdentifierType</a></td><td>
The method to use for identifying a certificate.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_X509CertificateRecordFields">X509CertificateRecordFields</a></td><td>
X.509 certificate record fields.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_X509CrlRecordFields">X509CrlRecordFields</a></td><td>
X.509 certificate revocation list record fields.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MimeKit_Cryptography_X509KeyUsageFlags">X509KeyUsageFlags</a></td><td>
X.509 key usage flags.</td></tr></table>&nbsp;
