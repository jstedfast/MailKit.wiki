# MessagePartial.Join Method (ParserOptions, IEnumerable(MessagePartial))
 

Joins the specified message/partial parts into the complete message.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static MimeMessage Join(
	ParserOptions options,
	IEnumerable<MessagePartial> partials
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options to use.</dd><dt>partials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_MessagePartial">MessagePartial</a>)<br />The list of partial message parts.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimeMessage">MimeMessage</a><br />The re-combined message.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*partials*is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
The last partial does not have a Total.

-or-

The number of partials provided does not match the expected count.

-or-

One or more partials is missing.</td></tr></table>

## Remarks
Combines all of the message/partial fragments into its original, complete, message.

## See Also


#### Reference
<a href="T_MimeKit_MessagePartial">MessagePartial Class</a><br /><a href="Overload_MimeKit_MessagePartial_Join">Join Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />