# HtmlEntityDecoder.Push Method 
 

Push the specified character into the HTML entity decoder.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Push(
	char c
)
```


#### Parameters
&nbsp;<dl><dt>c</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />The character.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the character was accepted; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*c* is the first character being pushed and was not the '&' character.</td></tr></table>

## Remarks

Pushes the specified character into the HTML entity decoder.

The first character pushed MUST be the '&' character.


## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlEntityDecoder">HtmlEntityDecoder Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />