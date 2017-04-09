# InternetAddressList&nbsp;Explicit Conversion (InternetAddressList to MailAddressCollection)
 

Explicit cast to convert a <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> to a <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">MailAddressCollection</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static explicit operator MailAddressCollection (
	InternetAddressList addresses
)
```


#### Parameters
&nbsp;<dl><dt>addresses</dt><dd>Type: <a href="T_MimeKit_InternetAddressList">MimeKit.InternetAddressList</a><br />The addresses.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">MailAddressCollection</a><br />The equivalent <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">MailAddressCollection</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/03tbzscz" target="_blank">InvalidCastException</a></td><td>*addresses* contains one or more group addresses and cannot be converted.</td></tr></table>

## Remarks
Casts a <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> to a <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">MailAddressCollection</a> in cases where you might want to make use of the System.Net.Mail APIs.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="Overload_MimeKit_InternetAddressList_op_Explicit">Explicit Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />