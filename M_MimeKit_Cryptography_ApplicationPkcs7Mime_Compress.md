# ApplicationPkcs7Mime.Compress Method (SecureMimeContext, MimeEntity)
 

Compresses the specified entity.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static ApplicationPkcs7Mime Compress(
	SecureMimeContext ctx,
	MimeEntity entity
)
```


#### Parameters
&nbsp;<dl><dt>ctx</dt><dd>Type: <a href="T_MimeKit_Cryptography_SecureMimeContext">MimeKit.Cryptography.SecureMimeContext</a><br />The S/MIME context to use for compressing.</dd><dt>entity</dt><dd>Type: <a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />The entity.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a><br />The compressed entity.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*ctx* is `null`.

-or-

*entity* is `null`.</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks

Compresses the specified entity using the specified <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.

Most mail clients, even among those that support S/MIME, do not support compression.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime Class</a><br /><a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Mime_Compress">Compress Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />