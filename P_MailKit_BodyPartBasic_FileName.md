# BodyPartBasic.FileName Property 
 

Get the name of the file.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public string FileName { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The name of the file.

## Remarks

First checks for the "filename" parameter on the Content-Disposition header. If that does not exist, then the "name" parameter on the Content-Type header is used.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Since the value of the Content-Disposition header is needed, it is necessary to include the <a href="T_MailKit_MessageSummaryItems">BodyStructure</a> flag when fetching summary information from an <a href="T_MailKit_IMailFolder">IMailFolder</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_BodyPartBasic">BodyPartBasic Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />