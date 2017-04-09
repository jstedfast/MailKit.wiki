# ParserOptions.ParameterComplianceMode Property 
 

Gets or sets the compliance mode that should be used when parsing Content-Type and Content-Disposition parameters.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public RfcComplianceMode ParameterComplianceMode { get; set; }
```


#### Property Value
Type: <a href="T_MimeKit_RfcComplianceMode">RfcComplianceMode</a><br />The RFC compliance mode.

## Remarks

In general, you'll probably want this value to be <a href="T_MimeKit_RfcComplianceMode">Loose</a> (the default) as it allows maximum interoperability with existing (broken) mail clients and other mail software such as sloppily written perl scripts (aka spambots).

Even in <a href="T_MimeKit_RfcComplianceMode">Strict</a> mode, the parameter parser is fairly liberal in what it accepts. Setting it to <a href="T_MimeKit_RfcComplianceMode">Loose</a> just makes it try harder to deal with garbage input.


## See Also


#### Reference
<a href="T_MimeKit_ParserOptions">ParserOptions Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />