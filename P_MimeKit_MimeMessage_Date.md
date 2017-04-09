# MimeMessage.Date Property 
 

Gets or sets the date of the message.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public DateTimeOffset Date { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a><br />The date of the message.

## Remarks
If the date is not explicitly set before the message is written to a stream, the date will default to the exact moment when it is written to said stream.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />