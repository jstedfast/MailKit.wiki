# MessageSummaryItems Enumeration
 

A bitfield of <a href="T_MailKit_MessageSummary">MessageSummary</a> fields.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum MessageSummaryItems
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.None">**None**</td><td>0</td><td>Don't fetch any summary items.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.Body">**Body**</td><td>1</td><td>
Fetch the <a href="P_MailKit_MessageSummary_Body">Body</a>.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Unlike BodyStructure, `Body` will not populate the <a href="P_MailKit_BodyPart_ContentType">ContentType</a> parameters nor will it populate the <a href="P_MailKit_BodyPartBasic_ContentDisposition">ContentDisposition</a>, <a href="P_MailKit_BodyPartBasic_ContentLanguage">ContentLanguage</a> or <a href="P_MailKit_BodyPartBasic_ContentLocation">ContentLocation</a> properties of each <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a> body part. This makes `Body` far less useful than `BodyStructure` especially when it is desirable to determine whether or not a body part is an attachment.</td></tr></table></td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.BodyStructure">**BodyStructure**</td><td>4</td><td>
Fetch the <a href="P_MailKit_MessageSummary_Body">Body</a> (but with more details than Body).
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Unlike Body, `BodyStructure` will also populate the <a href="P_MailKit_BodyPart_ContentType">ContentType</a> parameters as well as the <a href="P_MailKit_BodyPartBasic_ContentDisposition">ContentDisposition</a>, <a href="P_MailKit_BodyPartBasic_ContentLanguage">ContentLanguage</a> and <a href="P_MailKit_BodyPartBasic_ContentLocation">ContentLocation</a> properties of each <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a> body part. The `Content-Disposition` information is especially important when trying to determine whether or not a body part is an attachment, for example.</td></tr></table></td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.Envelope">**Envelope**</td><td>8</td><td>Fetch the <a href="P_MailKit_MessageSummary_Envelope">Envelope</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.Flags">**Flags**</td><td>16</td><td>Fetch the <a href="P_MailKit_MessageSummary_Flags">Flags</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.InternalDate">**InternalDate**</td><td>32</td><td>Fetch the <a href="P_MailKit_MessageSummary_InternalDate">InternalDate</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.Size">**Size**</td><td>64</td><td>Fetch the <a href="P_MailKit_MessageSummary_Size">Size</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.MessageSize">**MessageSize**</td><td>64</td><td> **Obsolete. **Fetch the <a href="P_MailKit_MessageSummary_Size">Size</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.ModSeq">**ModSeq**</td><td>128</td><td>Fetch the <a href="P_MailKit_MessageSummary_ModSeq">ModSeq</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.References">**References**</td><td>256</td><td>Fetch the <a href="P_MailKit_MessageSummary_References">References</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.UniqueId">**UniqueId**</td><td>512</td><td>Fetch the <a href="P_MailKit_MessageSummary_UniqueId">UniqueId</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.GMailMessageId">**GMailMessageId**</td><td>1024</td><td>Fetch the <a href="P_MailKit_MessageSummary_GMailMessageId">GMailMessageId</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.GMailThreadId">**GMailThreadId**</td><td>2048</td><td>Fetch the <a href="P_MailKit_MessageSummary_GMailThreadId">GMailThreadId</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.GMailLabels">**GMailLabels**</td><td>4096</td><td>Fetch the <a href="P_MailKit_MessageSummary_GMailLabels">GMailLabels</a>.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.All">**All**</td><td>120</td><td>A macro for Envelope, Flags, InternalDate, and Size.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.Fast">**Fast**</td><td>112</td><td>A macro for Flags, InternalDate, and Size.</td></tr><tr><td /><td target="F:MailKit.MessageSummaryItems.Full">**Full**</td><td>121</td><td>A macro for Body, Envelope, Flags, InternalDate, and Size.</td></tr></table>

## Remarks
MessageSummaryItems are used to specify which properties of <a href="T_MailKit_MessageSummary">MessageSummary</a> should be populated by calls to <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>, <a href="M_MailKit_IMailFolder_Fetch_8">Fetch(IList(Int32), MessageSummaryItems, CancellationToken)</a>, or <a href="M_MailKit_IMailFolder_Fetch_14">Fetch(Int32, Int32, MessageSummaryItems, CancellationToken)</a>.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />