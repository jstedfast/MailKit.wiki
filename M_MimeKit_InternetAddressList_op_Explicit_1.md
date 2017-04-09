# InternetAddressList&nbsp;Explicit Conversion (MailAddressCollection to InternetAddressList)
 

Explicit cast to convert a <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">MailAddressCollection</a> to a <a href="T_MimeKit_InternetAddressList">InternetAddressList</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static explicit operator InternetAddressList (
	MailAddressCollection addresses
)
```


#### Parameters
&nbsp;<dl><dt>addresses</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">System.Net.Mail.MailAddressCollection</a><br />The mail address.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_InternetAddressList">InternetAddressList</a><br />The equivalent <a href="T_MimeKit_InternetAddressList">InternetAddressList</a>.

## Remarks
Casts a <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">MailAddressCollection</a> to a <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> in cases where you might want to make use of the the superior MimeKit APIs.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="Overload_MimeKit_InternetAddressList_op_Explicit">Explicit Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />