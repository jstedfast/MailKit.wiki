# SecureMailboxAddress Constructor (Encoding, String, IEnumerable(String), String, String)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public SecureMailboxAddress(
	Encoding encoding,
	string name,
	IEnumerable<string> route,
	string address,
	string fingerprint
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The character encoding to be used for encoding the name.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the mailbox.</dd><dt>route</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The route of the mailbox.</dd><dt>address</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The address of the mailbox.</dd><dt>fingerprint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The fingerprint of the certificate belonging to the owner of the mailbox.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*encoding* is `null`.

-or-

*route* is `null`.

-or-

*address* is `null`.

-or-

*fingerprint* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress</a> with the specified fingerprint.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress Class</a><br /><a href="Overload_MimeKit_Cryptography_SecureMailboxAddress__ctor">SecureMailboxAddress Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />