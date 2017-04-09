# TnefPropertyReader.ReadValueAsDouble Method 
 

Reads the value as a double.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public double ReadValueAsDouble()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The value as a double.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>There are no more values to read or the value could not be read as a double.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/h20bzb5b" target="_blank">EndOfStreamException</a></td><td>The TNEF stream is truncated and the value could not be read.</td></tr></table>

## Remarks
Reads any numeric attribute or property value as a double.

## See Also


#### Reference
<a href="T_MimeKit_Tnef_TnefPropertyReader">TnefPropertyReader Class</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />