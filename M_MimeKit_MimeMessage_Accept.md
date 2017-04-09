# MimeMessage.Accept Method 
 

Dispatches to the specific visit method for this MIME message.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public virtual void Accept(
	MimeVisitor visitor
)
```


#### Parameters
&nbsp;<dl><dt>visitor</dt><dd>Type: <a href="T_MimeKit_MimeVisitor">MimeKit.MimeVisitor</a><br />The visitor.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*visitor* is `null`.</td></tr></table>

## Remarks
This default implementation for <a href="T_MimeKit_MimeMessage">MimeMessage</a> nodes calls <a href="M_MimeKit_MimeVisitor_VisitMimeMessage">VisitMimeMessage(MimeMessage)</a>. Override this method to call into a more specific method on a derived visitor class of the <a href="T_MimeKit_MimeVisitor">MimeVisitor</a> class. However, it should still support unknown visitors by calling <a href="M_MimeKit_MimeVisitor_VisitMimeMessage">VisitMimeMessage(MimeMessage)</a>.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />