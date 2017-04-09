# TnefPropertyType Enumeration
 

The type of value that a TNEF property contains.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum TnefPropertyType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Unspecified">**Unspecified**</td><td>0</td><td>The type of the property is unspecified.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Null">**Null**</td><td>1</td><td>The property has a null value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.I2">**I2**</td><td>2</td><td>The property has a signed 16-bit value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Long">**Long**</td><td>3</td><td>The property has a signed 32-bit value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.R4">**R4**</td><td>4</td><td>THe property has a 32-bit floating point value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Double">**Double**</td><td>5</td><td>The property has a 64-bit floating point value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Currency">**Currency**</td><td>6</td><td>The property has a 64-bit integer value representing 1/10000th of a monetary unit (i.e., 1/100th of a cent).</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.AppTime">**AppTime**</td><td>7</td><td>The property has a 64-bit integer value specifying the number of 100ns periods since Jan 1, 1601.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Error">**Error**</td><td>10</td><td>The property has a 32-bit error value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Boolean">**Boolean**</td><td>11</td><td>The property has a boolean value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Object">**Object**</td><td>13</td><td>The property has an embedded object value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.I8">**I8**</td><td>20</td><td>The property has a signed 64-bit value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.String8">**String8**</td><td>30</td><td>The property has a null-terminated 8-bit character string value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Unicode">**Unicode**</td><td>31</td><td>The property has a null-terminated unicode character string value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.SysTime">**SysTime**</td><td>64</td><td>The property has a 64-bit integer value specifying the number of 100ns periods since Jan 1, 1601.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.ClassId">**ClassId**</td><td>72</td><td>The property has an OLE GUID value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.Binary">**Binary**</td><td>258</td><td>The property has a binary blob value.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefPropertyType.MultiValued">**MultiValued**</td><td>4096</td><td>A flag indicating that the property contains multiple values.</td></tr></table>

## Remarks
The type of value that a TNEF property contains.

## See Also


#### Reference
<a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />