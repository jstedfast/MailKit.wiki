# DateUtils.FormatDate Method 
 

Formats the <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> as an rfc822 date string.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string FormatDate(
	DateTimeOffset date
)
```


#### Parameters
&nbsp;<dl><dt>date</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />The date.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The formatted string.

## Remarks
Formats the date and time in the format specified by rfc822, suitable for use in the Date header of MIME messages.

## See Also


#### Reference
<a href="T_MimeKit_Utils_DateUtils">DateUtils Class</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />