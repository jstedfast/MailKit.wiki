# DeliveryStatusNotification Enumeration
 

Delivery status notification types.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum DeliveryStatusNotification
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.DeliveryStatusNotification.Never">**Never**</td><td>0</td><td>Never send delivery status notifications.</td></tr><tr><td /><td target="F:MailKit.DeliveryStatusNotification.Success">**Success**</td><td>1</td><td>Send a notification on successful delivery to the recipient.</td></tr><tr><td /><td target="F:MailKit.DeliveryStatusNotification.Failure">**Failure**</td><td>2</td><td>Send a notification on failure to deliver to the recipient.</td></tr><tr><td /><td target="F:MailKit.DeliveryStatusNotification.Delay">**Delay**</td><td>4</td><td>Send a notification when the delivery to the recipient has been delayed for an unusual amount of time.</td></tr></table>

## Remarks
A set of flags that may be bitwise-or'd together to specify when a delivery status notification should be sent for a particlar recipient.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />