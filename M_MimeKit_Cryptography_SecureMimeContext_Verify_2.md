# SecureMimeContext.Verify Method (Stream, Stream)
 

Verify the specified content using the detached signature data.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override DigitalSignatureCollection Verify(
	Stream content,
	Stream signatureData
)
```


#### Parameters
&nbsp;<dl><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content.</dd><dt>signatureData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The detached signature data.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_DigitalSignatureCollection">DigitalSignatureCollection</a><br />A list of the digital signatures.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*content* is `null`.

-or-

*signatureData* is `null`.</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Verifies the specified content using the detached signature data.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext Class</a><br /><a href="Overload_MimeKit_Cryptography_SecureMimeContext_Verify">Verify Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />