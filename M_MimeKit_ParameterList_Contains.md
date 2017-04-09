# ParameterList.Contains Method (Parameter)
 

Checks if the <a href="T_MimeKit_ParameterList">ParameterList</a> contains the specified parameter.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Contains(
	Parameter param
)
```


#### Parameters
&nbsp;<dl><dt>param</dt><dd>Type: <a href="T_MimeKit_Parameter">MimeKit.Parameter</a><br />The parameter.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified parameter is contained; otherwise 

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/k5cf1d56" target="_blank">ICollection(T).Contains(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The *param* is `null`.</td></tr></table>

## Remarks
Determines whether or not the parameter list contains the specified parameter.

## See Also


#### Reference
<a href="T_MimeKit_ParameterList">ParameterList Class</a><br /><a href="Overload_MimeKit_ParameterList_Contains">Contains Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />