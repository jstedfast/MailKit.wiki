# ParameterList.Add Method (Parameter)
 

Adds the specified parameter.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Add(
	Parameter param
)
```


#### Parameters
&nbsp;<dl><dt>param</dt><dd>Type: <a href="T_MimeKit_Parameter">MimeKit.Parameter</a><br />The parameter to add.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/63ywd54z" target="_blank">ICollection(T).Add(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The *param* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>A parameter with the same name as *param* already exists.</td></tr></table>

## Remarks
Adds the specified parameter to the end of the list.

## See Also


#### Reference
<a href="T_MimeKit_ParameterList">ParameterList Class</a><br /><a href="Overload_MimeKit_ParameterList_Add">Add Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />