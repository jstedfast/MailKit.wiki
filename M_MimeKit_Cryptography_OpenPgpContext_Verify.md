# OpenPgpContext.Verify Method 
 

Verifies the specified content using the detached signatureData.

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
&nbsp;<dl><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content.</dd><dt>signatureData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The signature data.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_DigitalSignatureCollection">DigitalSignatureCollection</a><br />A list of digital signatures.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*content* is `null`.

-or-

*signatureData* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>*signatureData* does not contain valid PGP signature data.</td></tr></table>

## Remarks
Verifies the specified content using the detached signatureData.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />