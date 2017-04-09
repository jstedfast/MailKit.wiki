# MessageSummary.NormalizedSubject Property 
 

Gets the threadable subject.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public string NormalizedSubject { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The threadable subject.

#### Implements
<a href="P_MailKit_IMessageSummary_NormalizedSubject">IMessageSummary.NormalizedSubject</a><br />

## Remarks
A normalized Subject header value where prefixes such as "Re:", "Re[#]:", etc have been pruned.

## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />