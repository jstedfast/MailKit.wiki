# StatusItems Enumeration
 

Status items.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum StatusItems
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.StatusItems.None">**None**</td><td>0</td><td>No status requested.</td></tr><tr><td /><td target="F:MailKit.StatusItems.Count">**Count**</td><td>1</td><td>Updates <a href="P_MailKit_IMailFolder_Count">Count</a>.</td></tr><tr><td /><td target="F:MailKit.StatusItems.Recent">**Recent**</td><td>2</td><td>Updates <a href="P_MailKit_IMailFolder_Recent">Recent</a>.</td></tr><tr><td /><td target="F:MailKit.StatusItems.UidNext">**UidNext**</td><td>4</td><td>Updates <a href="P_MailKit_IMailFolder_UidNext">UidNext</a>.</td></tr><tr><td /><td target="F:MailKit.StatusItems.UidValidity">**UidValidity**</td><td>8</td><td>Updates <a href="P_MailKit_IMailFolder_UidValidity">UidValidity</a>.</td></tr><tr><td /><td target="F:MailKit.StatusItems.Unread">**Unread**</td><td>16</td><td>Updates <a href="P_MailKit_IMailFolder_Unread">Unread</a>.</td></tr><tr><td /><td target="F:MailKit.StatusItems.HighestModSeq">**HighestModSeq**</td><td>32</td><td>Updates <a href="P_MailKit_IMailFolder_HighestModSeq">HighestModSeq</a>.</td></tr><tr><td /><td target="F:MailKit.StatusItems.AppendLimit">**AppendLimit**</td><td>64</td><td>Updates <a href="P_MailKit_IMailFolder_AppendLimit">AppendLimit</a>.</td></tr></table>

## Remarks
Used with <a href="M_MailKit_IMailFolder_Status">Status(StatusItems, CancellationToken)</a>

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />