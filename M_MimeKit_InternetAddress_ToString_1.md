# InternetAddress.ToString Method (FormatOptions, Boolean)
 

Returns a string representation of the <a href="T_MimeKit_InternetAddress">InternetAddress</a>, optionally encoding it for transport.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract string ToString(
	FormatOptions options,
	bool encode
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>encode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, the <a href="T_MimeKit_InternetAddress">InternetAddress</a> will be encoded.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string representing the <a href="T_MimeKit_InternetAddress">InternetAddress</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*options* is `null`.</td></tr></table>

## Remarks

If the *encode* parameter is `true`, then this method will return an encoded version of the internet address according to the rules described in rfc2047.

However, if the *encode* parameter is `false`, then this method will return a string suitable only for display purposes.


## See Also


#### Reference
<a href="T_MimeKit_InternetAddress">InternetAddress Class</a><br /><a href="Overload_MimeKit_InternetAddress_ToString">ToString Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />