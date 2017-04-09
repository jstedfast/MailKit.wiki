# HeaderList.Replace Method (HeaderId, Encoding, String)
 

Replaces all headers with identical field names with the single specified header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Replace(
	HeaderId id,
	Encoding encoding,
	string value
)
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_MimeKit_HeaderId">MimeKit.HeaderId</a><br />The header identifier.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The character encoding to use for the value.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The header value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*encoding* is `null`.

-or-

*value* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*id* is not a valid <a href="T_MimeKit_HeaderId">HeaderId</a>.</td></tr></table>

## Remarks

Replaces all headers with identical field names with the single specified header.

If no headers with the specified field name exist, it is simply added.


## See Also


#### Reference
<a href="T_MimeKit_HeaderList">HeaderList Class</a><br /><a href="Overload_MimeKit_HeaderList_Replace">Replace Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />