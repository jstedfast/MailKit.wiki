# WindowsSecureMimeContext.Import Method (Stream, String)
 

Imports certificates and keys from a pkcs12-encoded stream.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override void Import(
	Stream stream,
	string password
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The raw certificate and key data.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The password to unlock the stream.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*stream* is `null`.

-or-

*password* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Importing keys is not supported by this cryptography context.</td></tr></table>

## Remarks
Imports certificates and keys from a pkcs12-encoded stream.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_WindowsSecureMimeContext">WindowsSecureMimeContext Class</a><br /><a href="Overload_MimeKit_Cryptography_WindowsSecureMimeContext_Import">Import Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />