# ThreadingAlgorithm Enumeration
 

An enumeration of threading algorithms.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public enum ThreadingAlgorithm
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.ThreadingAlgorithm.OrderedSubject">**OrderedSubject**</td><td>0</td><td>Thread messages based on their Subject headers.</td></tr><tr><td /><td target="F:MailKit.ThreadingAlgorithm.References">**References**</td><td>1</td><td>Threads messages based on their References, In-Reply-To, and Message-Id headers. This algorithm is far better than OrderedSubject but is also more expensive to calculate.</td></tr></table>

## Remarks
A threading algorithm is used to group messages and their replies together.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />