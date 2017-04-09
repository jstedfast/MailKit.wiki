# ApplicationPkcs7Signature.Accept Method 
 

Dispatches to the specific visit method for this MIME entity.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override void Accept(
	MimeVisitor visitor
)
```


#### Parameters
&nbsp;<dl><dt>visitor</dt><dd>Type: <a href="T_MimeKit_MimeVisitor">MimeKit.MimeVisitor</a><br />The visitor.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*visitor* is `null`.</td></tr></table>

## Remarks
This default implementation for <a href="T_MimeKit_Cryptography_ApplicationPkcs7Signature">ApplicationPkcs7Signature</a> nodes calls <a href="M_MimeKit_MimeVisitor_VisitApplicationPkcs7Signature">VisitApplicationPkcs7Signature(ApplicationPkcs7Signature)</a>. Override this method to call into a more specific method on a derived visitor class of the <a href="T_MimeKit_MimeVisitor">MimeVisitor</a> class. However, it should still support unknown visitors by calling <a href="M_MimeKit_MimeVisitor_VisitApplicationPkcs7Signature">VisitApplicationPkcs7Signature(ApplicationPkcs7Signature)</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Signature">ApplicationPkcs7Signature Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />