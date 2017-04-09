# GnuPGContext Class
 

A <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a> that uses the GnuPG keyrings.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_CryptographyContext">MimeKit.Cryptography.CryptographyContext</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_OpenPgpContext">MimeKit.Cryptography.OpenPgpContext</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Cryptography.GnuPGContext<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract class GnuPGContext : OpenPgpContext
```

The GnuPGContext type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_GnuPGContext__ctor">GnuPGContext</a></td><td>
Initializes a new instance of the GnuPGContext class.</td></tr></table>&nbsp;
<a href="#gnupgcontext-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_AutoKeyRetrieve">AutoKeyRetrieve</a></td><td>
Get or set whether unknown PGP keys should automtically be retrieved.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_DefaultEncryptionAlgorithm">DefaultEncryptionAlgorithm</a></td><td>
Get or set the default encryption algorithm.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_EncryptionProtocol">EncryptionProtocol</a></td><td>
Gets the encryption protocol.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_KeyExchangeProtocol">KeyExchangeProtocol</a></td><td>
Gets the key exchange protocol.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_KeyServer">KeyServer</a></td><td>
Get or set the key server to use when automatically retrieving keys.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_PublicKeyRingBundle">PublicKeyRingBundle</a></td><td>
Gets the public keyring bundle.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_PublicKeyRingPath">PublicKeyRingPath</a></td><td>
Gets the public keyring path.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_SecretKeyRingBundle">SecretKeyRingBundle</a></td><td>
Gets the secret keyring bundle.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_SecretKeyRingPath">SecretKeyRingPath</a></td><td>
Gets the secret keyring path.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_OpenPgpContext_SignatureProtocol">SignatureProtocol</a></td><td>
Gets the signature protocol.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr></table>&nbsp;
<a href="#gnupgcontext-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Decrypt">Decrypt(Stream)</a></td><td>
Decrypts the specified encryptedData.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Decrypt_1">Decrypt(Stream, DigitalSignatureCollection)</a></td><td>
Decrypts the specified encryptedData and extracts the digital signers if the content was also signed.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Dispose">Dispose()</a></td><td>
Releases all resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> object.
 (Inherited from <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_CryptographyContext_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> and optionally releases the managed resources.
 (Inherited from <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Encrypt_3">Encrypt(IEnumerable(PgpPublicKey), Stream)</a></td><td>
Encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Encrypt_2">Encrypt(IEnumerable(MailboxAddress), Stream)</a></td><td>
Encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Encrypt">Encrypt(EncryptionAlgorithm, IEnumerable(MailboxAddress), Stream)</a></td><td>
Encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Encrypt_1">Encrypt(EncryptionAlgorithm, IEnumerable(PgpPublicKey), Stream)</a></td><td>
Encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Export">Export(PgpPublicKeyRingBundle)</a></td><td>
Exports the specified public keys.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Export_2">Export(IEnumerable(PgpPublicKey))</a></td><td>
Exports the specified public keys.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Export_1">Export(IEnumerable(MailboxAddress))</a></td><td>
Exports the public keys for the specified mailboxes.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetDecryptedStream">GetDecryptedStream(Stream)</a></td><td>
Decrypts the specified encryptedData.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetDecryptedStream_1">GetDecryptedStream(Stream, DigitalSignatureCollection)</a></td><td>
Decrypts the specified encryptedData and extracts the digital signers if the content was also signed.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetDigestAlgorithm_1">GetDigestAlgorithm(String)</a></td><td>
Gets the digest algorithm from the micalg parameter value in a multipart/signed part.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetDigestAlgorithmName">GetDigestAlgorithmName</a></td><td>
Gets the string name of the digest algorithm for use with the micalg parameter of a multipart/signed part.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetPasswordForKey">GetPasswordForKey</a></td><td>
Gets the password for key.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetPrivateKey">GetPrivateKey(PgpSecretKey)</a></td><td>
Gets the private key from the specified secret key.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetPrivateKey_1">GetPrivateKey(Int64)</a></td><td>
Gets the private key.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetPublicKey">GetPublicKey</a></td><td>
Gets the public key associated with the mailbox address.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetPublicKeys">GetPublicKeys</a></td><td>
Gets the public keys for the specified mailbox addresses.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_GetSigningKey">GetSigningKey</a></td><td>
Gets the signing key associated with the mailbox address.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Import">Import(PgpPublicKeyRing)</a></td><td>
Imports a public pgp keyring.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Import_1">Import(PgpPublicKeyRingBundle)</a></td><td>
Imports a public pgp keyring bundle.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Import_2">Import(PgpSecretKeyRing)</a></td><td>
Imports a secret pgp keyring.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Import_3">Import(PgpSecretKeyRingBundle)</a></td><td>
Imports a secret pgp keyring bundle.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Import_4">Import(Stream)</a></td><td>
Imports public pgp keys from the specified stream.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_ImportSecretKeys">ImportSecretKeys</a></td><td> **Obsolete. **
Imports secret pgp keys from the specified stream.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_SavePublicKeyRingBundle">SavePublicKeyRingBundle</a></td><td>
Saves the public key-ring bundle.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_SaveSecretKeyRingBundle">SaveSecretKeyRingBundle</a></td><td>
Saves the secret key-ring bundle.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Sign_1">Sign(PgpSecretKey, DigestAlgorithm, Stream)</a></td><td>
Cryptographically signs the content.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Sign">Sign(MailboxAddress, DigestAlgorithm, Stream)</a></td><td>
Cryptographically signs the content.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_SignAndEncrypt_3">SignAndEncrypt(PgpSecretKey, DigestAlgorithm, IEnumerable(PgpPublicKey), Stream)</a></td><td>
Cryptographically signs and encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_SignAndEncrypt_1">SignAndEncrypt(MailboxAddress, DigestAlgorithm, IEnumerable(MailboxAddress), Stream)</a></td><td>
Cryptographically signs and encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_SignAndEncrypt_2">SignAndEncrypt(PgpSecretKey, DigestAlgorithm, EncryptionAlgorithm, IEnumerable(PgpPublicKey), Stream)</a></td><td>
Cryptographically signs and encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_SignAndEncrypt">SignAndEncrypt(MailboxAddress, DigestAlgorithm, EncryptionAlgorithm, IEnumerable(MailboxAddress), Stream)</a></td><td>
Cryptographically signs and encrypts the specified content for the specified recipients.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Supports">Supports</a></td><td>
Checks whether or not the specified protocol is supported.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_OpenPgpContext_Verify">Verify</a></td><td>
Verifies the specified content using the detached signatureData.
 (Inherited from <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.)</td></tr></table>&nbsp;
<a href="#gnupgcontext-class">Back to Top</a>

## Remarks
A <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a> that uses the GnuPG keyrings.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />