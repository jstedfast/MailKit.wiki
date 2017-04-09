# TnefPropertyReader.GetEmbeddedMessageReader Method 
 

Gets the embedded TNEF message reader.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public TnefReader GetEmbeddedMessageReader()
```


#### Return Value
Type: <a href="T_MimeKit_Tnef_TnefReader">TnefReader</a><br />The embedded TNEF message reader.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>
The property does not contain any more values.

-or-

The property value is not an embedded message.</td></tr></table>

## Remarks
Gets the embedded TNEF message reader.

## See Also


#### Reference
<a href="T_MimeKit_Tnef_TnefPropertyReader">TnefPropertyReader Class</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />