# Pop3Client.Timeout Property 
 

Gets or sets the timeout for network streaming operations, in milliseconds.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override int Timeout { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The timeout in milliseconds.

#### Implements
<a href="P_MailKit_IMailService_Timeout">IMailService.Timeout</a><br />

## Remarks
Gets or sets the underlying socket stream's <a href="http://msdn2.microsoft.com/en-us/library/7c9eh21k" target="_blank">ReadTimeout</a> and <a href="http://msdn2.microsoft.com/en-us/library/47k15968" target="_blank">WriteTimeout</a> values.

## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />