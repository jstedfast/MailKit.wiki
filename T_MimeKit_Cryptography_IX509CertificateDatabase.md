# IX509CertificateDatabase Interface
 

An interface for an X.509 Certificate database.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public interface IX509CertificateDatabase : IX509Store, 
	IDisposable
```

The IX509CertificateDatabase type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Add">Add(X509CertificateRecord)</a></td><td>
Add the specified certificate record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Add_1">Add(X509CrlRecord)</a></td><td>
Add the specified CRL record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Find_1">Find(X509Name, X509CrlRecordFields)</a></td><td>
Finds the CRL records for the specified issuer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Find_3">Find(X509Certificate, X509CertificateRecordFields)</a></td><td>
Find the specified certificate.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Find_4">Find(X509Crl, X509CrlRecordFields)</a></td><td>
Finds the specified certificate revocation list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Find_2">Find(IX509Selector, Boolean, X509CertificateRecordFields)</a></td><td>
Finds the certificate records matching the specified selector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Find">Find(MailboxAddress, DateTime, Boolean, X509CertificateRecordFields)</a></td><td>
Finds the certificate records for the specified mailbox.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_FindCertificates">FindCertificates</a></td><td>
Finds the certificates matching the specified selector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_FindPrivateKeys">FindPrivateKeys</a></td><td>
Finds the private keys matching the specified selector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_GetCrlStore">GetCrlStore</a></td><td>
Gets a certificate revocation list store.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetMatches</td><td> (Inherited from IX509Store.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Remove">Remove(X509CertificateRecord)</a></td><td>
Remove the specified certificate record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Remove_1">Remove(X509CrlRecord)</a></td><td>
Remove the specified CRL record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Update_1">Update(X509CrlRecord)</a></td><td>
Update the specified CRL record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Update">Update(X509CertificateRecord, X509CertificateRecordFields)</a></td><td>
Update the specified certificate record.</td></tr></table>&nbsp;
<a href="#ix509certificatedatabase-interface">Back to Top</a>

## Remarks
An X.509 certificate database is used for storing certificates, metdata related to the certificates (such as encryption algorithms supported by the associated client), certificate revocation lists (CRLs), and private keys.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />