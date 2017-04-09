# MessagePartial Constructor (String, Int32, Int32)
 

Initializes a new instance of the <a href="T_MimeKit_MessagePartial">MessagePartial</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MessagePartial(
	string id,
	int number,
	int total
)
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The id value shared among the partial message parts.</dd><dt>number</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The (1-based) part number for this partial message part.</dd><dt>total</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The total number of partial message parts.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*id* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*number* is less than `1`.

-or-

*total* is less than *number*.</td></tr></table>

## Remarks

Creates a new message/partial entity.

Three (3) parameters must be specified in the Content-Type header of a message/partial: id, number, and total.

The "id" parameter is a unique identifier used to match the parts together.

The "number" parameter is the sequential (1-based) index of the partial message fragment.

The "total" parameter is the total number of pieces that make up the complete message.


## See Also


#### Reference
<a href="T_MimeKit_MessagePartial">MessagePartial Class</a><br /><a href="Overload_MimeKit_MessagePartial__ctor">MessagePartial Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />