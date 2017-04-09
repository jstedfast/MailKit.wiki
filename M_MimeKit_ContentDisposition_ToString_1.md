# ContentDisposition.ToString Method (FormatOptions, Encoding, Boolean)
 

Serializes the <a href="T_MimeKit_ContentDisposition">ContentDisposition</a> to a string, optionally encoding the parameters.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string ToString(
	FormatOptions options,
	Encoding charset,
	bool encode
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>charset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The charset to be used when encoding the parameter values.</dd><dt>encode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, the parameter values will be encoded.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The serialized string.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*charset* is `null`.</td></tr></table>

## Remarks
Creates a string-representation of the <a href="T_MimeKit_ContentDisposition">ContentDisposition</a>, optionally encoding the parameters as they would be encoded for trabsport.

## See Also


#### Reference
<a href="T_MimeKit_ContentDisposition">ContentDisposition Class</a><br /><a href="Overload_MimeKit_ContentDisposition_ToString">ToString Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />