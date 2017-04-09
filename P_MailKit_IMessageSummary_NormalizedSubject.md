# IMessageSummary.NormalizedSubject Property 
 

Gets the normalized subject.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
string NormalizedSubject { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The normalized subject.

## Remarks

A normalized `Subject` header value where prefixes such as `"Re:"`, `"Re[#]:"` and `"FWD:"` have been pruned.

This property is typically used for threading messages by subject.


## See Also


#### Reference
<a href="T_MailKit_IMessageSummary">IMessageSummary Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />