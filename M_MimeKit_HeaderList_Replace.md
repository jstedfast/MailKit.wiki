# HeaderList.Replace Method (Header)
 

Replaces all headers with identical field names with the single specified header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Replace(
	Header header
)
```


#### Parameters
&nbsp;<dl><dt>header</dt><dd>Type: <a href="T_MimeKit_Header">MimeKit.Header</a><br />The header.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*header* is `null`.</td></tr></table>

## Remarks

Replaces all headers with identical field names with the single specified header.

If no headers with the specified field name exist, it is simply added.


## See Also


#### Reference
<a href="T_MimeKit_HeaderList">HeaderList Class</a><br /><a href="Overload_MimeKit_HeaderList_Replace">Replace Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />