# OpenPgpContext.Export Method (IEnumerable(PgpPublicKey))
 

Exports the specified public keys.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimePart Export(
	IEnumerable<PgpPublicKey> keys
)
```


#### Parameters
&nbsp;<dl><dt>keys</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(PgpPublicKey)<br />The keys.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimePart">MimePart</a><br />A new <a href="T_MimeKit_MimePart">MimePart</a> instance containing the exported public keys.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*keys* is `null`.</td></tr></table>

## Remarks
Exports the specified public keys.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="Overload_MimeKit_Cryptography_OpenPgpContext_Export">Export Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />