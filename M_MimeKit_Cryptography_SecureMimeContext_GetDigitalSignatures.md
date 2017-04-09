# SecureMimeContext.GetDigitalSignatures Method 
 

Gets the list of digital signatures.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected DigitalSignatureCollection GetDigitalSignatures(
	CmsSignedDataParser parser
)
```


#### Parameters
&nbsp;<dl><dt>parser</dt><dd>Type: CmsSignedDataParser<br />The CMS signed data parser.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_DigitalSignatureCollection">DigitalSignatureCollection</a><br />The digital signatures.

## Remarks

Gets the list of digital signatures.

This method is useful to call from within any custom <a href="Overload_MimeKit_Cryptography_SecureMimeContext_Verify.htm">Verify</a> method that you may implement in your own class.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />