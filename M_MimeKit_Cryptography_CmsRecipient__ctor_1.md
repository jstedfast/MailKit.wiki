# CmsRecipient Constructor (Stream, SubjectIdentifierType)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public CmsRecipient(
	Stream stream,
	SubjectIdentifierType recipientIdentifierType = SubjectIdentifierType.IssuerAndSerialNumber
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The stream containing the recipient's certificate.</dd><dt>recipientIdentifierType (Optional)</dt><dd>Type: <a href="T_MimeKit_Cryptography_SubjectIdentifierType">MimeKit.Cryptography.SubjectIdentifierType</a><br />The recipient identifier type.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks

Creates a new <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a>, loading the certificate from the specified stream.

The initial value of the <a href="P_MimeKit_Cryptography_CmsRecipient_EncryptionAlgorithms">EncryptionAlgorithms</a> property will be set to the Triple-DES encryption algorithm, which should be safe to assume for all modern S/MIME v3.x client implementations.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient Class</a><br /><a href="Overload_MimeKit_Cryptography_CmsRecipient__ctor">CmsRecipient Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />