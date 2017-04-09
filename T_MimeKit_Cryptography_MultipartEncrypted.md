# MultipartEncrypted Class
 

A multipart MIME part with a ContentType of multipart/encrypted containing an encrypted MIME part.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Multipart">MimeKit.Multipart</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Cryptography.MultipartEncrypted<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class MultipartEncrypted : Multipart
```

The MultipartEncrypted type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted__ctor">MultipartEncrypted()</a></td><td>
Initializes a new instance of the MultipartEncrypted class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted__ctor_1">MultipartEncrypted(MimeEntityConstructorArgs)</a></td><td>
Initializes a new instance of the MultipartEncrypted class.</td></tr></table>&nbsp;
<a href="#multipartencrypted-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Multipart_Boundary">Boundary</a></td><td>
Gets or sets the boundary.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentBase">ContentBase</a></td><td>
Gets or sets the base content URI.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentDisposition">ContentDisposition</a></td><td>
Gets or sets the content disposition.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentId">ContentId</a></td><td>
Gets or sets the content identifier.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentLocation">ContentLocation</a></td><td>
Gets or sets the content location.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentType">ContentType</a></td><td>
Gets the type of the content.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Multipart_Count">Count</a></td><td>
Gets the number of parts in the multipart.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Multipart_Epilogue">Epilogue</a></td><td>
Gets or sets the epilogue.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_Headers">Headers</a></td><td>
Gets the list of headers.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_IsAttachment">IsAttachment</a></td><td>
Gets a value indicating whether this <a href="T_MimeKit_MimePart">MimePart</a> is an attachment.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Multipart_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether this instance is read only.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Multipart_Item">Item</a></td><td>
Gets or sets the <a href="T_MimeKit_MimeEntity">MimeEntity</a> at the specified index.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Multipart_Preamble">Preamble</a></td><td>
Gets or sets the preamble.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr></table>&nbsp;
<a href="#multipartencrypted-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Accept">Accept</a></td><td>
Dispatches to the specific visit method for this MIME entity.
 (Overrides <a href="M_MimeKit_Multipart_Accept">Multipart.Accept(MimeVisitor)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_Add">Add</a></td><td>
Adds the specified part.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_Clear">Clear</a></td><td>
Clears the multipart.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_Contains">Contains</a></td><td>
Checks if the <a href="T_MimeKit_Multipart">Multipart</a> contains the specified part.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_CopyTo">CopyTo</a></td><td>
Copies all of the entities in the <a href="T_MimeKit_Multipart">Multipart</a> to the specified array.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_11">Create(IEnumerable(PgpPublicKey), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_10">Create(IEnumerable(MailboxAddress), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create">Create(EncryptionAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_5">Create(OpenPgpContext, IEnumerable(MailboxAddress), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_6">Create(OpenPgpContext, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_9">Create(PgpSecretKey, DigestAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_7">Create(MailboxAddress, DigestAlgorithm, IEnumerable(MailboxAddress), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_1">Create(OpenPgpContext, EncryptionAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_8">Create(PgpSecretKey, DigestAlgorithm, EncryptionAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_2">Create(OpenPgpContext, MailboxAddress, DigestAlgorithm, IEnumerable(MailboxAddress), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_4">Create(OpenPgpContext, PgpSecretKey, DigestAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Create_3">Create(OpenPgpContext, PgpSecretKey, DigestAlgorithm, EncryptionAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td> **Obsolete. **
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Decrypt">Decrypt()</a></td><td>
Decrypts the MultipartEncrypted part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Decrypt_1">Decrypt(DigitalSignatureCollection)</a></td><td>
Decrypts the MultipartEncrypted part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Decrypt_2">Decrypt(OpenPgpContext)</a></td><td>
Decrypts the MultipartEncrypted part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Decrypt_3">Decrypt(OpenPgpContext, DigitalSignatureCollection)</a></td><td>
Decrypts the MultipartEncrypted part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Encrypt_7">Encrypt(IEnumerable(PgpPublicKey), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Encrypt_6">Encrypt(IEnumerable(MailboxAddress), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Encrypt">Encrypt(EncryptionAlgorithm, IEnumerable(MailboxAddress), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Encrypt_1">Encrypt(EncryptionAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Encrypt_4">Encrypt(OpenPgpContext, IEnumerable(MailboxAddress), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Encrypt_5">Encrypt(OpenPgpContext, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Encrypt_2">Encrypt(OpenPgpContext, EncryptionAlgorithm, IEnumerable(MailboxAddress), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_Encrypt_3">Encrypt(OpenPgpContext, EncryptionAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_GetEnumerator">GetEnumerator</a></td><td>
Gets the enumerator for the children of the <a href="T_MimeKit_Multipart">Multipart</a>.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_IndexOf">IndexOf</a></td><td>
Gets the index of the specified part.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_Insert">Insert</a></td><td>
Inserts the part at the specified index.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_OnHeadersChanged">OnHeadersChanged</a></td><td>
Called when the headers change in some way.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_Prepare">Prepare</a></td><td>
Prepare the MIME entity for transport using the specified encoding constraints.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_Remove">Remove</a></td><td>
Removes the specified part.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_RemoveAt">RemoveAt</a></td><td>
Removes the part at the specified index.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_RemoveHeader">RemoveHeader</a></td><td>
Removes the header.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_SetHeader">SetHeader(String, Byte[])</a></td><td>
Sets the header using the raw value.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_SetHeader_1">SetHeader(String, String)</a></td><td>
Sets the header.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_SignAndEncrypt_7">SignAndEncrypt(PgpSecretKey, DigestAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_SignAndEncrypt_5">SignAndEncrypt(MailboxAddress, DigestAlgorithm, IEnumerable(MailboxAddress), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_SignAndEncrypt_6">SignAndEncrypt(PgpSecretKey, DigestAlgorithm, EncryptionAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_SignAndEncrypt_4">SignAndEncrypt(MailboxAddress, DigestAlgorithm, EncryptionAlgorithm, IEnumerable(MailboxAddress), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_SignAndEncrypt_1">SignAndEncrypt(OpenPgpContext, MailboxAddress, DigestAlgorithm, IEnumerable(MailboxAddress), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_SignAndEncrypt_3">SignAndEncrypt(OpenPgpContext, PgpSecretKey, DigestAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_SignAndEncrypt">SignAndEncrypt(OpenPgpContext, MailboxAddress, DigestAlgorithm, EncryptionAlgorithm, IEnumerable(MailboxAddress), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Cryptography_MultipartEncrypted_SignAndEncrypt_2">SignAndEncrypt(OpenPgpContext, PgpSecretKey, DigestAlgorithm, EncryptionAlgorithm, IEnumerable(PgpPublicKey), MimeEntity)</a></td><td>
Create a multipart/encrypted MIME part by signing and encrypting the specified entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MimeKit_MimeEntity">MimeEntity</a>.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_TryInit">TryInit</a></td><td>
Tries to use the given object to initialize the appropriate property.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_5">WriteTo(Stream, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_7">WriteTo(String, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_4">WriteTo(Stream, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_6">WriteTo(String, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_1">WriteTo(FormatOptions, Stream, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_3">WriteTo(FormatOptions, String, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_2">WriteTo(FormatOptions, String, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Multipart_WriteTo">WriteTo(FormatOptions, Stream, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_Multipart">Multipart</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_Multipart">Multipart</a>.)</td></tr></table>&nbsp;
<a href="#multipartencrypted-class">Back to Top</a>

## Remarks
This mime-type is common when dealing with PGP/MIME but is not used for S/MIME.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />