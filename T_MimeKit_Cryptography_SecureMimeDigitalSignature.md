# SecureMimeDigitalSignature Class
 

An S/MIME digital signature.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Cryptography.SecureMimeDigitalSignature<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class SecureMimeDigitalSignature : IDigitalSignature
```

The SecureMimeDigitalSignature type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_Chain">Chain</a></td><td>
Gets the certificate chain.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_ChainException">ChainException</a></td><td>
The exception that occurred, if any, while building the certificate chain.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_CreationDate">CreationDate</a></td><td>
Gets the creation date of the digital signature.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_DigestAlgorithm">DigestAlgorithm</a></td><td>
Gets the digest algorithm used for the signature.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_EncryptionAlgorithms">EncryptionAlgorithms</a></td><td>
Gets the list of encryption algorithms, in preferential order, that the signer's client supports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_PublicKeyAlgorithm">PublicKeyAlgorithm</a></td><td>
Gets the public key algorithm used for the signature.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_SignerCertificate">SignerCertificate</a></td><td>
Gets certificate used by the signer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_SignerInfo">SignerInfo</a></td><td>
Gets the signer info.</td></tr></table>&nbsp;
<a href="#securemimedigitalsignature-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMimeDigitalSignature_Verify">Verify</a></td><td>
Verifies the digital signature.</td></tr></table>&nbsp;
<a href="#securemimedigitalsignature-class">Back to Top</a>

## Remarks
An S/MIME digital signature.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />