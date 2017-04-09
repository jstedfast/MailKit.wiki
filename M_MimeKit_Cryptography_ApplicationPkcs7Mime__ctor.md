# ApplicationPkcs7Mime Constructor (SecureMimeType, Stream)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ApplicationPkcs7Mime(
	SecureMimeType type,
	Stream stream
)
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_MimeKit_Cryptography_SecureMimeType">MimeKit.Cryptography.SecureMimeType</a><br />The S/MIME type.</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content stream.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*type* is not a valid value.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*stream* does not support reading.

-or-

*stream* does not support seeking.</td></tr></table>

## Remarks

Creates a new MIME part with a Content-Type of application/pkcs7-mime and the *stream* as its content.

Unless you are writing your own pkcs7 implementation, you'll probably want to use the <a href="M_MimeKit_Cryptography_ApplicationPkcs7Mime_Compress_1">Compress(MimeEntity)</a>, <a href="M_MimeKit_Cryptography_ApplicationPkcs7Mime_Encrypt">Encrypt(CmsRecipientCollection, MimeEntity)</a>, and/or <a href="M_MimeKit_Cryptography_ApplicationPkcs7Mime_Sign">Sign(CmsSigner, MimeEntity)</a> method to create new instances of this class.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime Class</a><br /><a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Mime__ctor">ApplicationPkcs7Mime Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />