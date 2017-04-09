# Header Constructor (Encoding, HeaderId, String)
 

Initializes a new instance of the <a href="T_MimeKit_Header">Header</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Header(
	Encoding encoding,
	HeaderId id,
	string value
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The character encoding that should be used to encode the header value.</dd><dt>id</dt><dd>Type: <a href="T_MimeKit_HeaderId">MimeKit.HeaderId</a><br />The header identifier.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The value of the header.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*encoding* is `null`.

-or-

*value* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*id* is not a valid <a href="T_MimeKit_HeaderId">HeaderId</a>.</td></tr></table>

## Remarks
Creates a new message or entity header for the specified field and value pair. The encoding is used to determine which charset to use when encoding the value according to the rules of rfc2047.

## See Also


#### Reference
<a href="T_MimeKit_Header">Header Class</a><br /><a href="Overload_MimeKit_Header__ctor">Header Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />