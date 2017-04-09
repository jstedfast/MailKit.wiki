# NpgsqlCertificateDatabase Class
 

An X.509 certificate database built on PostgreSQL.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_X509CertificateDatabase">MimeKit.Cryptography.X509CertificateDatabase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_SqlCertificateDatabase">MimeKit.Cryptography.SqlCertificateDatabase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Cryptography.NpgsqlCertificateDatabase<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class NpgsqlCertificateDatabase : SqlCertificateDatabase
```

The NpgsqlCertificateDatabase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_NpgsqlCertificateDatabase__ctor">NpgsqlCertificateDatabase(DbConnection, String)</a></td><td>
Initializes a new instance of the NpgsqlCertificateDatabase class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_NpgsqlCertificateDatabase__ctor_1">NpgsqlCertificateDatabase(String, String)</a></td><td>
Initializes a new instance of the NpgsqlCertificateDatabase class.</td></tr></table>&nbsp;
<a href="#npgsqlcertificatedatabase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateDatabase_EncryptionAlgorithm">EncryptionAlgorithm</a></td><td>
Gets or sets the algorithm used for encrypting the private keys.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateDatabase_MinIterations">MinIterations</a></td><td>
Gets or sets the minimum iterations.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateDatabase_SaltSize">SaltSize</a></td><td>
Gets or sets the size of the salt.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr></table>&nbsp;
<a href="#npgsqlcertificatedatabase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Add">Add(X509CertificateRecord)</a></td><td>
Add the specified certificate record.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Add_1">Add(X509CrlRecord)</a></td><td>
Add the specified CRL record.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Dispose">Dispose()</a></td><td>
Releases all resource used by the <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a> object.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_MimeKit_Cryptography_SqliteCertificateDatabase">SqliteCertificateDatabase</a> and optionally releases the managed resources.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Finalize">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a> is reclaimed by garbage collection.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Find_1">Find(X509Name, X509CrlRecordFields)</a></td><td>
Finds the CRL records for the specified issuer.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Find_3">Find(X509Certificate, X509CertificateRecordFields)</a></td><td>
Find the specified certificate.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Find_4">Find(X509Crl, X509CrlRecordFields)</a></td><td>
Finds the specified certificate revocation list.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Find_2">Find(IX509Selector, Boolean, X509CertificateRecordFields)</a></td><td>
Finds the certificate records matching the specified selector.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Find">Find(MailboxAddress, DateTime, Boolean, X509CertificateRecordFields)</a></td><td>
Finds the certificate records for the specified mailbox.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_FindCertificates">FindCertificates</a></td><td>
Finds the certificates matching the specified selector.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_FindPrivateKeys">FindPrivateKeys</a></td><td>
Finds the private keys matching the specified selector.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_NpgsqlCertificateDatabase_GetCreateCertificatesTableCommand">GetCreateCertificatesTableCommand</a></td><td>
Gets the command to create the certificates table.
 (Overrides <a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetCreateCertificatesTableCommand">SqlCertificateDatabase.GetCreateCertificatesTableCommand(DbConnection)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_NpgsqlCertificateDatabase_GetCreateCrlsTableCommand">GetCreateCrlsTableCommand</a></td><td>
Gets the command to create the CRLs table.
 (Overrides <a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetCreateCrlsTableCommand">SqlCertificateDatabase.GetCreateCrlsTableCommand(DbConnection)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetCrlStore">GetCrlStore</a></td><td>
Gets a certificate revocation list store.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetDeleteCommand">GetDeleteCommand(X509CertificateRecord)</a></td><td>
Gets the database command to delete the specified certificate record.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetDeleteCommand_1">GetDeleteCommand(X509CrlRecord)</a></td><td>
Gets the database command to delete the specified CRL record.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetInsertCommand">GetInsertCommand(X509CertificateRecord)</a></td><td>
Gets the database command to insert the specified certificate record.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetInsertCommand_1">GetInsertCommand(X509CrlRecord)</a></td><td>
Gets the database command to insert the specified CRL record.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectAllCrlsCommand">GetSelectAllCrlsCommand</a></td><td>
Gets the database command to select all CRLs in the table.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand_1">GetSelectCommand(X509Name, X509CrlRecordFields)</a></td><td>
Gets the database command to select the CRL records matching the specified issuer.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand_3">GetSelectCommand(X509Certificate, X509CertificateRecordFields)</a></td><td>
Gets the database command to select the record matching the specified certificate.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand_4">GetSelectCommand(X509Crl, X509CrlRecordFields)</a></td><td>
Gets the database command to select the record for the specified CRL.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand_2">GetSelectCommand(IX509Selector, Boolean, Boolean, X509CertificateRecordFields)</a></td><td>
Gets the database command to select the certificate records for the specified mailbox.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand">GetSelectCommand(MailboxAddress, DateTime, Boolean, X509CertificateRecordFields)</a></td><td>
Gets the database command to select the certificate records for the specified mailbox.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetUpdateCommand_1">GetUpdateCommand(X509CrlRecord)</a></td><td>
Gets the database command to update the specified CRL record.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetUpdateCommand">GetUpdateCommand(X509CertificateRecord, X509CertificateRecordFields)</a></td><td>
Gets the database command to update the specified record.
 (Inherited from <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetValue">GetValue(X509CertificateRecord, String)</a></td><td>
Gets the value for the specified column.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Remove">Remove(X509CertificateRecord)</a></td><td>
Remove the specified certificate record.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Remove_1">Remove(X509CrlRecord)</a></td><td>
Remove the specified CRL record.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Update_1">Update(X509CrlRecord)</a></td><td>
Update the specified CRL record.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Update">Update(X509CertificateRecord, X509CertificateRecordFields)</a></td><td>
Update the specified certificate record.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr></table>&nbsp;
<a href="#npgsqlcertificatedatabase-class">Back to Top</a>

## Remarks

An X.509 certificate database is used for storing certificates, metdata related to the certificates (such as encryption algorithms supported by the associated client), certificate revocation lists (CRLs), and private keys.

This particular database uses PostgreSQL to store the data.


## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />