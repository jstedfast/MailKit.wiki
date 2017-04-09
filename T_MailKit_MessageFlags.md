# MessageFlags Enumeration
 

An enumeration of message flags.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum MessageFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.MessageFlags.None">**None**</td><td>0</td><td>No message flags are set.</td></tr><tr><td /><td target="F:MailKit.MessageFlags.Seen">**Seen**</td><td>1</td><td>The message has been read.</td></tr><tr><td /><td target="F:MailKit.MessageFlags.Answered">**Answered**</td><td>2</td><td>The message has been answered (replied to).</td></tr><tr><td /><td target="F:MailKit.MessageFlags.Flagged">**Flagged**</td><td>4</td><td>The message has been flagged for importance.</td></tr><tr><td /><td target="F:MailKit.MessageFlags.Deleted">**Deleted**</td><td>8</td><td>The message has been marked for deletion.</td></tr><tr><td /><td target="F:MailKit.MessageFlags.Draft">**Draft**</td><td>16</td><td>The message is marked as a draft.</td></tr><tr><td /><td target="F:MailKit.MessageFlags.Recent">**Recent**</td><td>32</td><td>The message has just recently arrived in the folder.</td></tr><tr><td /><td target="F:MailKit.MessageFlags.UserDefined">**UserDefined**</td><td>64</td><td>User-defined flags are allowed by the folder.</td></tr></table>

## Remarks
An enumeration of message flags.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />