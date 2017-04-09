# MessageSummary.BodyParts Property 
 

Gets the body parts of the message.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<BodyPartBasic> BodyParts { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>)<br />The body parts.

#### Implements
<a href="P_MailKit_IMessageSummary_BodyParts">IMessageSummary.BodyParts</a><br />

## Remarks

Traverses over the <a href="P_MailKit_MessageSummary_Body">Body</a>, enumerating all of the <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a> objects.

In order for this to work, it is necessary to include <a href="T_MailKit_MessageSummaryItems">BodyStructure</a> or <a href="T_MailKit_MessageSummaryItems">Body</a> when fetching summary information from a <a href="T_MailKit_IMailFolder">IMailFolder</a>.


## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />