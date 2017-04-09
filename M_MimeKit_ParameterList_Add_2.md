# ParameterList.Add Method (String, String, String)
 

Adds a parameter with the specified name and value.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Add(
	string charset,
	string name,
	string value
)
```


#### Parameters
&nbsp;<dl><dt>charset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The character encoding.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The parameter name.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The parameter value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*charset* is `null`.

-or-

*name* is `null`.

-or-

*value* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*charset* cannot be empty.

-or-

*name* contains illegal characters.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*charset* is not supported.</td></tr></table>

## Remarks
Adds a new parameter to the list with the specified name and value.

## See Also


#### Reference
<a href="T_MimeKit_ParameterList">ParameterList Class</a><br /><a href="Overload_MimeKit_ParameterList_Add">Add Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />