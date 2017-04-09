# MessageThreader.GetThreadableSubject Method 
 

Gets the threadable subject.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static string GetThreadableSubject(
	string subject,
	out int replyDepth
)
```


#### Parameters
&nbsp;<dl><dt>subject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The Subject header value.</dd><dt>replyDepth</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The reply depth.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The threadable subject.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*subject* is `null`.</td></tr></table>

## Remarks
Gets the threadable subject.

## See Also


#### Reference
<a href="T_MailKit_MessageThreader">MessageThreader Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />