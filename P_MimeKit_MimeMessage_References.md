# MimeMessage.References Property 
 

Gets or sets the list of references to other messages.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MessageIdList References { get; }
```


#### Property Value
Type: <a href="T_MimeKit_MessageIdList">MessageIdList</a><br />The references.

## Remarks
The References header contains a chain of Message-Ids back to the original message that started the thread.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />