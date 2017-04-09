# DomainList Constructor (IEnumerable(String))
 

Initializes a new instance of the <a href="T_MimeKit_DomainList">DomainList</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public DomainList(
	IEnumerable<string> domains
)
```


#### Parameters
&nbsp;<dl><dt>domains</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />A domain list.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*domains* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_DomainList">DomainList</a> based on the domains provided.

## See Also


#### Reference
<a href="T_MimeKit_DomainList">DomainList Class</a><br /><a href="Overload_MimeKit_DomainList__ctor">DomainList Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />