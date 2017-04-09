# Pop3CommandException Constructor (String, String, Exception)
 

Initializes a new instance of the <a href="T_MailKit_Net_Pop3_Pop3CommandException">Pop3CommandException</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Pop3CommandException(
	string message,
	string statusText,
	Exception innerException
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message.</dd><dt>statusText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The response status text.</dd><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />An inner exception.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*statusText* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_Net_Pop3_Pop3CommandException">Pop3CommandException</a>.

## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3CommandException">Pop3CommandException Class</a><br /><a href="Overload_MailKit_Net_Pop3_Pop3CommandException__ctor">Pop3CommandException Overload</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />