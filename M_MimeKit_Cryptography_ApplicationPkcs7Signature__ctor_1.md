# ApplicationPkcs7Signature Constructor (Stream)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_ApplicationPkcs7Signature">ApplicationPkcs7Signature</a> class with a Content-Type of application/pkcs7-signature.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ApplicationPkcs7Signature(
	Stream stream
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content stream.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*stream* does not support reading.

-or-

*stream* does not support seeking.</td></tr></table>

## Remarks
Creates a new MIME part with a Content-Type of application/pkcs7-signature and the *stream* as its content.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Signature">ApplicationPkcs7Signature Class</a><br /><a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Signature__ctor">ApplicationPkcs7Signature Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />