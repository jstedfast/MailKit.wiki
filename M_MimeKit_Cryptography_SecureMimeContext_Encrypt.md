# SecureMimeContext.Encrypt Method (CmsRecipientCollection, Stream)
 

Encrypts the specified content for the specified recipients.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ApplicationPkcs7Mime Encrypt(
	CmsRecipientCollection recipients,
	Stream content
)
```


#### Parameters
&nbsp;<dl><dt>recipients</dt><dd>Type: <a href="T_MimeKit_Cryptography_CmsRecipientCollection">MimeKit.Cryptography.CmsRecipientCollection</a><br />The recipients.</dd><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a><br />A new <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a> instance containing the encrypted content.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*recipients* is `null`.

-or-

*content* is `null`.</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Encrypts the specified content for the specified recipients.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext Class</a><br /><a href="Overload_MimeKit_Cryptography_SecureMimeContext_Encrypt">Encrypt Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />