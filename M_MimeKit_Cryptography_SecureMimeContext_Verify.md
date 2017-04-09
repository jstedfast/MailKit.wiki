# SecureMimeContext.Verify Method (Stream, DigitalSignatureCollection)
 

Verify the digital signatures of the specified signed data and extract the original content.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Stream Verify(
	Stream signedData,
	out DigitalSignatureCollection signatures
)
```


#### Parameters
&nbsp;<dl><dt>signedData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The signed data.</dd><dt>signatures</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigitalSignatureCollection">MimeKit.Cryptography.DigitalSignatureCollection</a><br />The digital signatures.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />The extracted content stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*signedData* is `null`.</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Verifies the digital signatures of the specified signed data and extracts the original content.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext Class</a><br /><a href="Overload_MimeKit_Cryptography_SecureMimeContext_Verify">Verify Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />