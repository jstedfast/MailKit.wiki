# ParserOptions.RegisterMimeType Method 
 

Registers the <a href="T_MimeKit_MimeEntity">MimeEntity</a> subclass for the specified mime-type.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void RegisterMimeType(
	string mimeType,
	Type type
)
```


#### Parameters
&nbsp;<dl><dt>mimeType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The MIME type.</dd><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />A custom subclass of <a href="T_MimeKit_MimeEntity">MimeEntity</a>.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*mimeType* is `null`.

-or-

*type* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*type* is not a subclass of <a href="T_MimeKit_Multipart">Multipart</a>, <a href="T_MimeKit_MimePart">MimePart</a>, or <a href="T_MimeKit_MessagePart">MessagePart</a>.

-or-

*type* does not have a constructor that takes only a <a href="T_MimeKit_MimeEntityConstructorArgs">MimeEntityConstructorArgs</a> argument.</td></tr></table>

## Remarks
Your custom <a href="T_MimeKit_MimeEntity">MimeEntity</a> class should not subclass <a href="T_MimeKit_MimeEntity">MimeEntity</a> directly, but rather it should subclass <a href="T_MimeKit_Multipart">Multipart</a>, <a href="T_MimeKit_MimePart">MimePart</a>, <a href="T_MimeKit_MessagePart">MessagePart</a>, or one of their derivatives.

## See Also


#### Reference
<a href="T_MimeKit_ParserOptions">ParserOptions Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />