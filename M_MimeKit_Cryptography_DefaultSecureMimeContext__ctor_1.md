# DefaultSecureMimeContext Constructor (IX509CertificateDatabase)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">DefaultSecureMimeContext</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public DefaultSecureMimeContext(
	IX509CertificateDatabase database
)
```


#### Parameters
&nbsp;<dl><dt>database</dt><dd>Type: <a href="T_MimeKit_Cryptography_IX509CertificateDatabase">MimeKit.Cryptography.IX509CertificateDatabase</a><br />The certificate database.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*database* is `null`.</td></tr></table>

## Remarks
This constructor is useful for supplying a custom <a href="T_MimeKit_Cryptography_IX509CertificateDatabase">IX509CertificateDatabase</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">DefaultSecureMimeContext Class</a><br /><a href="Overload_MimeKit_Cryptography_DefaultSecureMimeContext__ctor">DefaultSecureMimeContext Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />