# MessageSummary.Date Property 
 

Gets the Date header value.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public DateTimeOffset Date { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a><br />The date.

#### Implements
<a href="P_MailKit_IMessageSummary_Date">IMessageSummary.Date</a><br />

## Remarks
Gets the Date header value. If the Date header is not present, the arrival date is used. If neither are known, <a href="http://msdn2.microsoft.com/en-us/library/bb302973" target="_blank">MinValue</a> is returned.

## See Also


#### Reference
<a href="T_MailKit_MessageSummary">MessageSummary Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />