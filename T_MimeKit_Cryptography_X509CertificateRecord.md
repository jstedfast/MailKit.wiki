# X509CertificateRecord Class
 

An X.509 certificate record.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Cryptography.X509CertificateRecord<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class X509CertificateRecord
```

The X509CertificateRecord type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateRecord__ctor">X509CertificateRecord()</a></td><td>
Initializes a new instance of the X509CertificateRecord class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateRecord__ctor_1">X509CertificateRecord(X509Certificate)</a></td><td>
Initializes a new instance of the X509CertificateRecord class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateRecord__ctor_2">X509CertificateRecord(X509Certificate, AsymmetricKeyParameter)</a></td><td>
Initializes a new instance of the X509CertificateRecord class.</td></tr></table>&nbsp;
<a href="#x509certificaterecord-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_Algorithms">Algorithms</a></td><td>
Gets or sets the encryption algorithm capabilities.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_AlgorithmsUpdated">AlgorithmsUpdated</a></td><td>
Gets or sets the date when the algorithms were last updated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_BasicConstraints">BasicConstraints</a></td><td>
Gets the basic constraints of the certificate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_Certificate">Certificate</a></td><td>
Gets the certificate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_Fingerprint">Fingerprint</a></td><td>
Gets the fingerprint of the certificate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_Id">Id</a></td><td>
Gets the identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_IssuerName">IssuerName</a></td><td>
Gets the certificate issuer's name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_IsTrusted">IsTrusted</a></td><td>
Gets or sets a value indicating whether the certificate is trusted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_KeyUsage">KeyUsage</a></td><td>
Gets the key usage flags for the certificate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_NotAfter">NotAfter</a></td><td>
Gets the end date and time where the certificate is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_NotBefore">NotBefore</a></td><td>
Gets the starting date and time where the certificate is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_PrivateKey">PrivateKey</a></td><td>
Gets the private key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_SerialNumber">SerialNumber</a></td><td>
Gets the serial number of the certificate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateRecord_SubjectEmail">SubjectEmail</a></td><td>
Gets the subject email address.</td></tr></table>&nbsp;
<a href="#x509certificaterecord-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#x509certificaterecord-class">Back to Top</a>

## Remarks
Represents an X.509 certificate record loaded from a database.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />