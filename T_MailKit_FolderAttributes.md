# FolderAttributes Enumeration
 

Folder attributes as used by <a href="P_MailKit_IMailFolder_Attributes">Attributes</a>.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum FolderAttributes
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.FolderAttributes.None">**None**</td><td>0</td><td>The folder does not have any attributes.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.NoInferiors">**NoInferiors**</td><td>1</td><td>It is not possible for any subfolders to exist under the folder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.NoSelect">**NoSelect**</td><td>2</td><td>It is not possible to select the folder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Marked">**Marked**</td><td>4</td><td>The folder has been marked as possibly containing new messages since the folder was last selected.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Unmarked">**Unmarked**</td><td>8</td><td>The folder does not contain any new messages since the folder was last selected.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.NonExistent">**NonExistent**</td><td>16</td><td>The folder does not exist, but is simply a place-holder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Subscribed">**Subscribed**</td><td>32</td><td>The folder is subscribed.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Remote">**Remote**</td><td>64</td><td>The folder is remote.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.HasChildren">**HasChildren**</td><td>128</td><td>The folder has subfolders.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.HasNoChildren">**HasNoChildren**</td><td>256</td><td>The folder does not have any subfolders.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.All">**All**</td><td>512</td><td>The folder is a special "All" folder containing an aggregate of all messages.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Archive">**Archive**</td><td>1024</td><td>The folder is a special "Archive" folder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Drafts">**Drafts**</td><td>2048</td><td>The folder is the special "Drafts" folder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Flagged">**Flagged**</td><td>4096</td><td>The folder is the special "Flagged" folder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Inbox">**Inbox**</td><td>8192</td><td>The folder is the special "Inbox" folder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Junk">**Junk**</td><td>16384</td><td>The folder is the special "Junk" folder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Sent">**Sent**</td><td>32768</td><td>The folder is the special "Sent" folder.</td></tr><tr><td /><td target="F:MailKit.FolderAttributes.Trash">**Trash**</td><td>65536</td><td>The folder is the special "Trash" folder.</td></tr></table>

## Remarks
Folder attributes as used by <a href="P_MailKit_IMailFolder_Attributes">Attributes</a>.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />