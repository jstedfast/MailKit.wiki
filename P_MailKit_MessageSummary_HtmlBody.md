# MessageSummary.HtmlBody Property 
 

Gets the html body part of the message if it exists.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public BodyPartText HtmlBody { get; }
```


#### Property Value
Type: <a href="T_MailKit_BodyPartText">BodyPartText</a><br />The html body if it exists; otherwise, `null`.

#### Implements
<a href="P_MailKit_IMessageSummary_HtmlBody">IMessageSummary.HtmlBody</a><br />

## Remarks

Gets the `text/html` body part of the message.

In order for this to work properly, it is necessary to include <a href="T_MailKit_MessageSummaryItems">BodyStructure</a> when fetching summary information from a <a href="T_MailKit_IMailFolder">IMailFolder</a>.


## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />