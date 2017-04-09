# MimeMessage.XPriority Property 
 

Get or set the value of the X-Priority header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public XMessagePriority XPriority { get; set; }
```


#### Property Value
Type: <a href="T_MimeKit_XMessagePriority">XMessagePriority</a><br />The priority.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*value* is not a valid <a href="T_MimeKit_MessagePriority">MessagePriority</a>.</td></tr></table>

## Remarks
Gets or sets the value of the X-Priority header.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />