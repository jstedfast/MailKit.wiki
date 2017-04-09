# SearchQuery.GMailMessageId Method 
 

Match messages that have the specified GMail message identifier.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static NumericSearchQuery GMailMessageId(
	ulong id
)
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The GMail message identifier.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_NumericSearchQuery">NumericSearchQuery</a><br />A <a href="T_MailKit_Search_NumericSearchQuery">NumericSearchQuery</a>.

## Remarks
This search term can only be used with GMail.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />