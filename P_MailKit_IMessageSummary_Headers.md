# IMessageSummary.Headers Property 
 

Gets the list of headers, if available.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
HeaderList Headers { get; }
```


#### Property Value
Type: <a href="T_MimeKit_HeaderList">HeaderList</a><br />The list of headers.

## Remarks

Gets the list of headers, if available.

This property will only be set if the <a href="M_MailKit_IMailFolder_Fetch">Fetch(IList(UniqueId), MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a>. method is used.


## See Also


#### Reference
<a href="T_MailKit_IMessageSummary">IMessageSummary Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />