# MessagePartial.Split Method 
 

Splits the specified message into multiple messages.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<MimeMessage> Split(
	MimeMessage message,
	int maxSize
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="T_MimeKit_MimeMessage">MimeKit.MimeMessage</a><br />The message.</dd><dt>maxSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum size for each message body.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MimeKit_MimeMessage">MimeMessage</a>)<br />An enumeration of partial messages.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*message* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*maxSize* is less than `1`.</td></tr></table>

## Remarks
Splits the specified message into multiple messages, each with a message/partial body no larger than the max size specified.

## See Also


#### Reference
<a href="T_MimeKit_MessagePartial">MessagePartial Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />