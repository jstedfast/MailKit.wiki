# OpenPgpContext.AutoKeyRetrieve Property 
 

Get or set whether unknown PGP keys should automtically be retrieved.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool AutoKeyRetrieve { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if unknown PGP keys should automatically be retrieved; otherwise, `false`.

## Remarks

Gets or sets whether or not the <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a> should automatically fetch keys as needed from the keyserver when verifying signatures.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Requires a valid <a href="P_MimeKit_Cryptography_OpenPgpContext_KeyServer">KeyServer</a> to be set.</td></tr></table>

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />