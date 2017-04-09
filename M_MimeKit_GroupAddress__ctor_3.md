# GroupAddress Constructor (Encoding, String, IEnumerable(InternetAddress))
 

Initializes a new instance of the <a href="T_MimeKit_GroupAddress">GroupAddress</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public GroupAddress(
	Encoding encoding,
	string name,
	IEnumerable<InternetAddress> addresses
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The character encoding to be used for encoding the name.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the group.</dd><dt>addresses</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_InternetAddress">InternetAddress</a>)<br />A list of addresses.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*encoding* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_GroupAddress">GroupAddress</a> with the specified name and list of addresses. The specified text encoding is used when encoding the name according to the rules of rfc2047.

## See Also


#### Reference
<a href="T_MimeKit_GroupAddress">GroupAddress Class</a><br /><a href="Overload_MimeKit_GroupAddress__ctor">GroupAddress Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />