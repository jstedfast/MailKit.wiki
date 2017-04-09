# SqlCertificateDatabase Class
 

An abstract X.509 certificate database built on generic SQL storage.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_X509CertificateDatabase">MimeKit.Cryptography.X509CertificateDatabase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Cryptography.SqlCertificateDatabase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_NpgsqlCertificateDatabase">MimeKit.Cryptography.NpgsqlCertificateDatabase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_SqliteCertificateDatabase">MimeKit.Cryptography.SqliteCertificateDatabase</a><br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract class SqlCertificateDatabase : X509CertificateDatabase
```

The SqlCertificateDatabase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase__ctor">SqlCertificateDatabase</a></td><td>
Initializes a new instance of the SqlCertificateDatabase class.</td></tr></table>&nbsp;
<a href="#sqlcertificatedatabase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateDatabase_EncryptionAlgorithm">EncryptionAlgorithm</a></td><td>
Gets or sets the algorithm used for encrypting the private keys.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateDatabase_MinIterations">MinIterations</a></td><td>
Gets or sets the minimum iterations.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_Cryptography_X509CertificateDatabase_SaltSize">SaltSize</a></td><td>
Gets or sets the size of the salt.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr></table>&nbsp;
<a href="#sqlcertificatedatabase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Add">Add(X509CertificateRecord)</a></td><td>
Add the specified certificate record.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Add_1">Add(X509CrlRecord)</a></td><td>
Add the specified CRL record.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_Dispose">Dispose()</a></td><td>
Releases all resource used by the <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a> object.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_MimeKit_Cryptography_SqliteCertificateDatabase">SqliteCertificateDatabase</a> and optionally releases the managed resources.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_Dispose_1">X509CertificateDatabase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetCreateCertificatesTableCommand">GetCreateCertificatesTableCommand</a></td><td>
Gets the command to create the certificates table.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetCreateCrlsTableCommand">GetCreateCrlsTableCommand</a></td><td>
Gets the command to create the CRLs table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetCrlStore">GetCrlStore</a></td><td>
Gets a certificate revocation list store.
 (Inherited from <a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetDeleteCommand">GetDeleteCommand(X509CertificateRecord)</a></td><td>
Gets the database command to delete the specified certificate record.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetDeleteCommand">X509CertificateDatabase.GetDeleteCommand(X509CertificateRecord)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetDeleteCommand_1">GetDeleteCommand(X509CrlRecord)</a></td><td>
Gets the database command to delete the specified CRL record.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetDeleteCommand_1">X509CertificateDatabase.GetDeleteCommand(X509CrlRecord)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetInsertCommand">GetInsertCommand(X509CertificateRecord)</a></td><td>
Gets the database command to insert the specified certificate record.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetInsertCommand">X509CertificateDatabase.GetInsertCommand(X509CertificateRecord)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetInsertCommand_1">GetInsertCommand(X509CrlRecord)</a></td><td>
Gets the database command to insert the specified CRL record.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetInsertCommand_1">X509CertificateDatabase.GetInsertCommand(X509CrlRecord)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectAllCrlsCommand">GetSelectAllCrlsCommand</a></td><td>
Gets the database command to select all CRLs in the table.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetSelectAllCrlsCommand">X509CertificateDatabase.GetSelectAllCrlsCommand()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand_1">GetSelectCommand(X509Name, X509CrlRecordFields)</a></td><td>
Gets the database command to select the CRL records matching the specified issuer.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetSelectCommand_1">X509CertificateDatabase.GetSelectCommand(X509Name, X509CrlRecordFields)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand_3">GetSelectCommand(X509Certificate, X509CertificateRecordFields)</a></td><td>
Gets the database command to select the record matching the specified certificate.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetSelectCommand_3">X509CertificateDatabase.GetSelectCommand(X509Certificate, X509CertificateRecordFields)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand_4">GetSelectCommand(X509Crl, X509CrlRecordFields)</a></td><td>
Gets the database command to select the record for the specified CRL.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetSelectCommand_4">X509CertificateDatabase.GetSelectCommand(X509Crl, X509CrlRecordFields)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand_2">GetSelectCommand(IX509Selector, Boolean, Boolean, X509CertificateRecordFields)</a></td><td>
Gets the database command to select the certificate records for the specified mailbox.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetSelectCommand_2">X509CertificateDatabase.GetSelectCommand(IX509Selector, Boolean, Boolean, X509CertificateRecordFields)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetSelectCommand">GetSelectCommand(MailboxAddress, DateTime, Boolean, X509CertificateRecordFields)</a></td><td>
Gets the database command to select the certificate records for the specified mailbox.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetSelectCommand">X509CertificateDatabase.GetSelectCommand(MailboxAddress, DateTime, Boolean, X509CertificateRecordFields)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetUpdateCommand_1">GetUpdateCommand(X509CrlRecord)</a></td><td>
Gets the database command to update the specified CRL record.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetUpdateCommand_1">X509CertificateDatabase.GetUpdateCommand(X509CrlRecord)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_SqlCertificateDatabase_GetUpdateCommand">GetUpdateCommand(X509CertificateRecord, X509CertificateRecordFields)</a></td><td>
Gets the database command to update the specified record.
 (Overrides <a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetUpdateCommand">X509CertificateDatabase.GetUpdateCommand(X509CertificateRecord, X509CertificateRecordFields)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Cryptography_X509CertificateDatabase_GetValue">GetValue(X509CertificateRecord, String)</a></td><td>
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
<a href="#sqlcertificatedatabase-class">Back to Top</a>

## Remarks

An X.509 certificate database is used for storing certificates, metdata related to the certificates (such as encryption algorithms supported by the associated client), certificate revocation lists (CRLs), and private keys.

This particular database uses SQLite to store the data.


## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />