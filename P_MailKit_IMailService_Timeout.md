# IMailService.Timeout Property 
 

Get or set the timeout for network streaming operations, in milliseconds.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
int Timeout { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The timeout in milliseconds.

## Remarks
Gets or sets the underlying socket stream's <a href="http://msdn2.microsoft.com/en-us/library/7c9eh21k" target="_blank">ReadTimeout</a> and <a href="http://msdn2.microsoft.com/en-us/library/47k15968" target="_blank">WriteTimeout</a> values.

## See Also


#### Reference
<a href="T_MailKit_IMailService">IMailService Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />