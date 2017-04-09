# ParameterList.TryGetValue Method (String, String)
 

Gets the value of the parameter with the specified name.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	string name,
	out string value
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The parameter name.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The parameter value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the parameter exists; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*name* is `null`.</td></tr></table>

## Remarks
Gets the value of the parameter with the specified name.

## See Also


#### Reference
<a href="T_MimeKit_ParameterList">ParameterList Class</a><br /><a href="Overload_MimeKit_ParameterList_TryGetValue">TryGetValue Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />