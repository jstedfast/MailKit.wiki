# TnefPart.ExtractAttachments Method 
 

Extracts the embedded attachments from the TNEF data.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<MimeEntity> ExtractAttachments()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MimeKit_MimeEntity">MimeEntity</a>)<br />The attachments.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="P_MimeKit_MimePart_ContentObject">ContentObject</a> property is `null`.</td></tr></table>

## Remarks
Parses the TNEF data and extracts all of the embedded file attachments.

## See Also


#### Reference
<a href="T_MimeKit_Tnef_TnefPart">TnefPart Class</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />