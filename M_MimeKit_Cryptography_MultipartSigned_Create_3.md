# MultipartSigned.Create Method (SecureMimeContext, CmsSigner, MimeEntity)
 

Creates a new <a href="T_MimeKit_Cryptography_MultipartSigned">MultipartSigned</a>.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static MultipartSigned Create(
	SecureMimeContext ctx,
	CmsSigner signer,
	MimeEntity entity
)
```


#### Parameters
&nbsp;<dl><dt>ctx</dt><dd>Type: <a href="T_MimeKit_Cryptography_SecureMimeContext">MimeKit.Cryptography.SecureMimeContext</a><br />The S/MIME context to use for signing.</dd><dt>signer</dt><dd>Type: <a href="T_MimeKit_Cryptography_CmsSigner">MimeKit.Cryptography.CmsSigner</a><br />The signer.</dd><dt>entity</dt><dd>Type: <a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />The entity to sign.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_MultipartSigned">MultipartSigned</a><br />A new <a href="T_MimeKit_Cryptography_MultipartSigned">MultipartSigned</a> instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*ctx* is `null`.

-or-

*signer* is `null`.

-or-

*entity* is `null`.</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Cryptographically signs the entity using the supplied signer in order to generate a detached signature and then adds the entity along with the detached signature data to a new multipart/signed part.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_MultipartSigned">MultipartSigned Class</a><br /><a href="Overload_MimeKit_Cryptography_MultipartSigned_Create">Create Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />