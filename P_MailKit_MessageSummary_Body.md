# MessageSummary.Body Property 
 

Gets the body structure of the message, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public BodyPart Body { get; set; }
```


#### Property Value
Type: <a href="T_MailKit_BodyPart">BodyPart</a><br />The body structure of the message.

#### Implements
<a href="P_MailKit_IMessageSummary_Body">IMessageSummary.Body</a><br />

## Remarks

The body will be one of <a href="T_MailKit_BodyPartText">BodyPartText</a>, <a href="T_MailKit_BodyPartMessage">BodyPartMessage</a>, <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>, or <a href="T_MailKit_BodyPartMultipart">BodyPartMultipart</a>.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">BodyStructure</a> or <a href="T_MailKit_MessageSummaryItems">Body</a> flag is used when fetching summary information from a <a href="T_MailKit_IMailFolder">IMailFolder</a>.


## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />