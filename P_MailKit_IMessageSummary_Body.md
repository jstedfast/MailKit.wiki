# IMessageSummary.Body Property 
 

Gets the body structure of the message, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
BodyPart Body { get; }
```


#### Property Value
Type: <a href="T_MailKit_BodyPart">BodyPart</a><br />The body structure of the message.

## Remarks

The body will be one of <a href="T_MailKit_BodyPartText">BodyPartText</a>, <a href="T_MailKit_BodyPartMessage">BodyPartMessage</a>, <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>, or <a href="T_MailKit_BodyPartMultipart">BodyPartMultipart</a>.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">Body</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_IMessageSummary">IMessageSummary Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />