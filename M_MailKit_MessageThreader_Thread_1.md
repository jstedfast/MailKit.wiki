# MessageThreader.Thread Method (IEnumerable(IMessageSummary), ThreadingAlgorithm, IList(OrderBy))
 

Threads the messages according to the specified threading algorithm and sorts the resulting threads by the specified ordering.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static IList<MessageThread> Thread(
	this IEnumerable<IMessageSummary> messages,
	ThreadingAlgorithm algorithm,
	IList<OrderBy> orderBy
)
```


#### Parameters
&nbsp;<dl><dt>messages</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MailKit_IMessageSummary">IMessageSummary</a>)<br />The messages.</dd><dt>algorithm</dt><dd>Type: <a href="T_MailKit_ThreadingAlgorithm">MailKit.ThreadingAlgorithm</a><br />The threading algorithm.</dd><dt>orderBy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_Search_OrderBy">OrderBy</a>)<br />The requested sort ordering.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_MailKit_MessageThread">MessageThread</a>)<br />The threaded messages.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MailKit_IMessageSummary">IMessageSummary</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*messages* is `null`.

-or-

*orderBy* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*algorithm* is not a valid threading algorithm.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*messages* contains one or more items that is missing information needed for threading or sorting.

-or-

*orderBy* is an empty list.</td></tr></table>

## Remarks
Threads the messages according to the specified threading algorithm and sorts the resulting threads by the specified ordering.

## See Also


#### Reference
<a href="T_MailKit_MessageThreader">MessageThreader Class</a><br /><a href="Overload_MailKit_MessageThreader_Thread">Thread Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />