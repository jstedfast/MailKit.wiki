# ParameterList.Item Property (Int32)
 

Gets or sets the <a href="T_MimeKit_Parameter">Parameter</a> at the specified index.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Parameter this[
	int index
] { get; set; }
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index.</dd></dl>

#### Property Value
Type: <a href="T_MimeKit_Parameter">Parameter</a><br />The parameter at the specified index.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ewthkb10" target="_blank">IList(T).Item(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The *value* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>The *index* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>A parameter with the same name as *value* already exists.</td></tr></table>

## Remarks
Gets or sets the <a href="T_MimeKit_Parameter">Parameter</a> at the specified index.

## See Also


#### Reference
<a href="T_MimeKit_ParameterList">ParameterList Class</a><br /><a href="Overload_MimeKit_ParameterList_Item">Item Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />