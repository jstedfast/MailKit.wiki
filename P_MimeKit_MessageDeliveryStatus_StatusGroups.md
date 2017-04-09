# MessageDeliveryStatus.StatusGroups Property 
 

Get the groups of delivery status fields.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public HeaderListCollection StatusGroups { get; }
```


#### Property Value
Type: <a href="T_MimeKit_HeaderListCollection">HeaderListCollection</a><br />The fields.

## Remarks

Gets the groups of delivery status fields. The first <a href="T_MimeKit_HeaderList">HeaderList</a> contains the per-message fields while each remaining <a href="T_MimeKit_HeaderList">HeaderList</a> contains fields that pertain to particular recipients of the message.

For more information about these fields and their values, check out <a href="https://tools.ietf.org/html/rfc3464">rfc3464</a>.

<a href="https://tools.ietf.org/html/rfc3464#section-2.2">Section 2.2</a> defines the per-message fields while <a href="https://tools.ietf.org/html/rfc3464#section-2.3">Section 2.3</a> defines the per-recipient fields.


## See Also


#### Reference
<a href="T_MimeKit_MessageDeliveryStatus">MessageDeliveryStatus Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />