# MailboxAddress.EncodeAddrspec Method 
 

Encode an addrspec token according to IDN encoding rules.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string EncodeAddrspec(
	string addrspec
)
```


#### Parameters
&nbsp;<dl><dt>addrspec</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The addrspec token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The encoded addrspec token.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*addrspec* is `null`.</td></tr></table>

## Remarks
Encodes an addrspec token according to IDN encoding rules.

## See Also


#### Reference
<a href="T_MimeKit_MailboxAddress">MailboxAddress Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />