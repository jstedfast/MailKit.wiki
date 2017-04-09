# CryptographyContext.Create Method 
 

Creates a new <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> for the specified protocol.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static CryptographyContext Create(
	string protocol
)
```


#### Parameters
&nbsp;<dl><dt>protocol</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The protocol.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a><br />The <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> for the protocol.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*protocol* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>There are no supported <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>s that support the specified *protocol*.</td></tr></table>

## Remarks

Creates a new <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> for the specified protocol.

The default <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> types can over overridden by calling the <a href="M_MimeKit_Cryptography_CryptographyContext_Register_2">Register(Type)</a> method with the preferred type.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />