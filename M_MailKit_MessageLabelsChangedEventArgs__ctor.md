# MessageLabelsChangedEventArgs Constructor (Int32, UniqueId, IList(String))
 

Initializes a new instance of the <a href="T_MailKit_MessageLabelsChangedEventArgs">MessageLabelsChangedEventArgs</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public MessageLabelsChangedEventArgs(
	int index,
	UniqueId uid,
	IList<string> labels
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The message index.</dd><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique id of the message.</dd><dt>labels</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The message labels.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*labels* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is out of range.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_MessageLabelsChangedEventArgs">MessageLabelsChangedEventArgs</a>.

## See Also


#### Reference
<a href="T_MailKit_MessageLabelsChangedEventArgs">MessageLabelsChangedEventArgs Class</a><br /><a href="Overload_MailKit_MessageLabelsChangedEventArgs__ctor">MessageLabelsChangedEventArgs Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />