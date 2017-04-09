# ParameterList.Item Property (String)
 

Gets or sets the value of a parameter with the specified name.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string this[
	string name
] { get; set; }
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The parameter name.</dd></dl>

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The value of the specified parameter if it exists; otherwise `null`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*name* is `null`.

-or-

*value* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The *name* contains illegal characters.</td></tr></table>

## Remarks
Gets or sets the value of a parameter with the specified name.

## See Also


#### Reference
<a href="T_MimeKit_ParameterList">ParameterList Class</a><br /><a href="Overload_MimeKit_ParameterList_Item">Item Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />