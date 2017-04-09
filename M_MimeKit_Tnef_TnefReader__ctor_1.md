# TnefReader Constructor (Stream, Int32, TnefComplianceMode)
 

Initializes a new instance of the <a href="T_MimeKit_Tnef_TnefReader">TnefReader</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public TnefReader(
	Stream inputStream,
	int defaultMessageCodepage,
	TnefComplianceMode complianceMode
)
```


#### Parameters
&nbsp;<dl><dt>inputStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The input stream.</dd><dt>defaultMessageCodepage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The default message codepage.</dd><dt>complianceMode</dt><dd>Type: <a href="T_MimeKit_Tnef_TnefComplianceMode">MimeKit.Tnef.TnefComplianceMode</a><br />The compliance mode.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*inputStream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*defaultMessageCodepage* is not a valid codepage.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*defaultMessageCodepage* is not a supported codepage.</td></tr><tr><td><a href="T_MimeKit_Tnef_TnefException">TnefException</a></td><td>The TNEF stream is corrupted or invalid.</td></tr></table>

## Remarks

When reading a TNEF stream using the <a href="T_MimeKit_Tnef_TnefComplianceMode">Strict</a> mode, a <a href="T_MimeKit_Tnef_TnefException">TnefException</a> will be thrown immediately at the first sign of invalid or corrupted data.

When reading a TNEF stream using the <a href="T_MimeKit_Tnef_TnefComplianceMode">Loose</a> mode, however, compliance issues are accumulated in the <a href="P_MimeKit_Tnef_TnefReader_ComplianceMode">ComplianceMode</a> property, but exceptions are not raised unless the stream is too corrupted to continue.


## See Also


#### Reference
<a href="T_MimeKit_Tnef_TnefReader">TnefReader Class</a><br /><a href="Overload_MimeKit_Tnef_TnefReader__ctor">TnefReader Overload</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />