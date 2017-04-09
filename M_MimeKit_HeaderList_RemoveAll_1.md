# HeaderList.RemoveAll Method (String)
 

Removes all of the headers matching the specified field name.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void RemoveAll(
	string field
)
```


#### Parameters
&nbsp;<dl><dt>field</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the header field.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*field* is `null`.</td></tr></table>

## Remarks
Removes all of the headers matching the specified field name.

## See Also


#### Reference
<a href="T_MimeKit_HeaderList">HeaderList Class</a><br /><a href="Overload_MimeKit_HeaderList_RemoveAll">RemoveAll Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />