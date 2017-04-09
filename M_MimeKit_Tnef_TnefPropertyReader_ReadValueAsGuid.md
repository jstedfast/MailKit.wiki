# TnefPropertyReader.ReadValueAsGuid Method 
 

Reads the value as a GUID.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Guid ReadValueAsGuid()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The value as a GUID.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>There are no more values to read or the value could not be read as a GUID.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/h20bzb5b" target="_blank">EndOfStreamException</a></td><td>The TNEF stream is truncated and the value could not be read.</td></tr></table>

## Remarks
Reads any Class ID value as a GUID.

## See Also


#### Reference
<a href="T_MimeKit_Tnef_TnefPropertyReader">TnefPropertyReader Class</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />