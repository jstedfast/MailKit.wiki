# GroupAddress.Members Property 
 

Gets the members of the group.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public InternetAddressList Members { get; }
```


#### Property Value
Type: <a href="T_MimeKit_InternetAddressList">InternetAddressList</a><br />The list of members.

## Remarks
Represents the member addresses of the group. Typically the member addresses will be of the <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> variety, but it is possible for groups to contain other groups.

## See Also


#### Reference
<a href="T_MimeKit_GroupAddress">GroupAddress Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />