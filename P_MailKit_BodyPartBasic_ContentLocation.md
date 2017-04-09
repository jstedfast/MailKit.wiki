# BodyPartBasic.ContentLocation Property 
 

Gets the Content-Location of the body part, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Uri ContentLocation { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a><br />The content location.

## Remarks

Gets the Content-Location of the body part, if available.

The Content-Location value is only retrieved if the <a href="T_MailKit_MessageSummaryItems">BodyStructure</a> flag is used when fetching summary information from an <a href="T_MailKit_IMailFolder">IMailFolder</a>.


## See Also


#### Reference
<a href="T_MailKit_BodyPartBasic">BodyPartBasic Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />