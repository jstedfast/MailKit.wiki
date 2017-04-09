# BodyPartBasic.ContentDisposition Property 
 

Gets the Content-Disposition of the body part, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public ContentDisposition ContentDisposition { get; set; }
```


#### Property Value
Type: <a href="T_MimeKit_ContentDisposition">ContentDisposition</a><br />The content disposition.

## Remarks

Gets the Content-Disposition of the body part, if available.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>The Content-Disposition value is only retrieved if the <a href="T_MailKit_MessageSummaryItems">BodyStructure</a> flag is used when fetching summary information from an <a href="T_MailKit_IMailFolder">IMailFolder</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_BodyPartBasic">BodyPartBasic Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />