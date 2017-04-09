# TnefPart.ConvertToMessage Method 
 

Converts the TNEF content into a <a href="T_MimeKit_MimeMessage">MimeMessage</a>.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeMessage ConvertToMessage()
```


#### Return Value
Type: <a href="T_MimeKit_MimeMessage">MimeMessage</a><br />A message representing the TNEF data in MIME format.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="P_MimeKit_MimePart_ContentObject">ContentObject</a> property is `null`.</td></tr></table>

## Remarks
TNEF data often contains properties that map to <a href="T_MimeKit_MimeMessage">MimeMessage</a> headers. TNEF data also often contains file attachments which will be mapped to MIME parts.

## See Also


#### Reference
<a href="T_MimeKit_Tnef_TnefPart">TnefPart Class</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />