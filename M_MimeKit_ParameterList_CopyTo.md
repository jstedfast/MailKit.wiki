# ParameterList.CopyTo Method 
 

Copies all of the contained parameters to the specified array.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	Parameter[] array,
	int arrayIndex
)
```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_MimeKit_Parameter">MimeKit.Parameter</a>[]<br />The array to copy the parameters to.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index into the array.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0efx51xw" target="_blank">ICollection(T).CopyTo(T[], Int32)</a><br />

## Remarks
Copies all of the parameters within the <a href="T_MimeKit_ParameterList">ParameterList</a> into the array, starting at the specified array index.

## See Also


#### Reference
<a href="T_MimeKit_ParameterList">ParameterList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />