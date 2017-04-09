# IMessageSummary.Envelope Property 
 

Gets the envelope of the message, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Envelope Envelope { get; }
```


#### Property Value
Type: <a href="T_MailKit_Envelope">Envelope</a><br />The envelope of the message.

## Remarks

The envelope of a message contains information such as the date the message was sent, the subject of the message, the sender of the message, who the message was sent to, which message(s) the message may be in reply to, and the message id.

This property will only be set if the <a href="T_MailKit_MessageSummaryItems">Envelope</a> flag is passed to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.


## See Also


#### Reference
<a href="T_MailKit_IMessageSummary">IMessageSummary Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />