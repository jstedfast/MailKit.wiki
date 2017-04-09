# MimeEntity Constructor (MimeEntityConstructorArgs)
 

Initializes a new instance of the <a href="T_MimeKit_MimeEntity">MimeEntity</a> class based on the <a href="T_MimeKit_MimeEntityConstructorArgs">MimeEntityConstructorArgs</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected MimeEntity(
	MimeEntityConstructorArgs args
)
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="T_MimeKit_MimeEntityConstructorArgs">MimeKit.MimeEntityConstructorArgs</a><br />Information used by the constructor.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*args* is `null`.</td></tr></table>

## Remarks
Custom <a href="T_MimeKit_MimeEntity">MimeEntity</a> subclasses MUST implement this constructor in order to register it using <a href="M_MimeKit_ParserOptions_RegisterMimeType">RegisterMimeType(String, Type)</a>.

## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="Overload_MimeKit_MimeEntity__ctor">MimeEntity Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />