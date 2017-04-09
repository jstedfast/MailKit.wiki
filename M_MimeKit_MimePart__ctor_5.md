# MimePart Constructor (String, String, Object[])
 

Initializes a new instance of the <a href="T_MimeKit_MimePart">MimePart</a> class with the specified media type and subtype.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimePart(
	string mediaType,
	string mediaSubtype,
	params Object[] args
)
```


#### Parameters
&nbsp;<dl><dt>mediaType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The media type.</dd><dt>mediaSubtype</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The media subtype.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />An array of initialization parameters: headers and part content.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*mediaType* is `null`.

-or-

*mediaSubtype* is `null`.

-or-

*args* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*args* contains more than one <a href="T_MimeKit_IContentObject">IContentObject</a> or <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.

-or-

*args* contains one or more arguments of an unknown type.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_MimePart">MimePart</a> with the specified media type and subtype.

## See Also


#### Reference
<a href="T_MimeKit_MimePart">MimePart Class</a><br /><a href="Overload_MimeKit_MimePart__ctor">MimePart Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />