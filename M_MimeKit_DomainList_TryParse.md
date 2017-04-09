# DomainList.TryParse Method 
 

Tries to parse a list of domains.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	string text,
	out DomainList route
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to parse.</dd><dt>route</dt><dd>Type: <a href="T_MimeKit_DomainList">MimeKit.DomainList</a><br />The parsed DomainList.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if a <a href="T_MimeKit_DomainList">DomainList</a> was successfully parsed; `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr></table>

## Remarks
Attempts to parse a <a href="T_MimeKit_DomainList">DomainList</a> from the supplied text. The index will only be updated if a <a href="T_MimeKit_DomainList">DomainList</a> was successfully parsed.

## See Also


#### Reference
<a href="T_MimeKit_DomainList">DomainList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />