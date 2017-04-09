# BodyPartBasic.IsAttachment Property 
 

Determines whether or not the body part is an attachment.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public bool IsAttachment { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if this part is an attachment; otherwise, `false`.

## Remarks

Determines whether or not the body part is an attachment based on the value of the Content-Disposition.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Since the value of the Content-Disposition header is needed, it is necessary to include the <a href="T_MailKit_MessageSummaryItems">BodyStructure</a> flag when fetching summary information from an <a href="T_MailKit_IMailFolder">IMailFolder</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_BodyPartBasic">BodyPartBasic Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />