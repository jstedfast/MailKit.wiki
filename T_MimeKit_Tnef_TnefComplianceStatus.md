# TnefComplianceStatus Enumeration
 

A bitfield of potential TNEF compliance issues.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum TnefComplianceStatus
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.Compliant">**Compliant**</td><td>0</td><td>The TNEF stream has no errors.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.AttributeOverflow">**AttributeOverflow**</td><td>1</td><td>The TNEF stream has too many attributes.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidAttribute">**InvalidAttribute**</td><td>2</td><td>The TNEF stream has one or more invalid attributes.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidAttributeChecksum">**InvalidAttributeChecksum**</td><td>4</td><td>The TNEF stream has one or more attributes with invalid checksums.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidAttributeLength">**InvalidAttributeLength**</td><td>8</td><td>The TNEF stream has one more more attributes with an invalid length.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidAttributeLevel">**InvalidAttributeLevel**</td><td>16</td><td>The TNEF stream has one or more attributes with an invalid level.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidAttributeValue">**InvalidAttributeValue**</td><td>32</td><td>The TNEF stream has one or more attributes with an invalid value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidDate">**InvalidDate**</td><td>64</td><td>The TNEF stream has one or more attributes with an invalid date value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidMessageClass">**InvalidMessageClass**</td><td>128</td><td>The TNEF stream has one or more invalid MessageClass attributes.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidMessageCodepage">**InvalidMessageCodepage**</td><td>256</td><td>The TNEF stream has one or more invalid MessageCodepage attributes.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidPropertyLength">**InvalidPropertyLength**</td><td>512</td><td>The TNEF stream has one or more invalid property lengths.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidRowCount">**InvalidRowCount**</td><td>1024</td><td>The TNEF stream has one or more invalid row counts.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidTnefSignature">**InvalidTnefSignature**</td><td>2048</td><td>The TNEF stream has an invalid signature value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.InvalidTnefVersion">**InvalidTnefVersion**</td><td>4096</td><td>The TNEF stream has an invalid version value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.NestingTooDeep">**NestingTooDeep**</td><td>8192</td><td>The TNEF stream is nested too deeply.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.StreamTruncated">**StreamTruncated**</td><td>16384</td><td>The TNEF stream is truncated.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefComplianceStatus.UnsupportedPropertyType">**UnsupportedPropertyType**</td><td>32768</td><td>The TNEF stream has one or more unsupported property types.</td></tr></table>

## Remarks
A bitfield of potential TNEF compliance issues.

## See Also


#### Reference
<a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />