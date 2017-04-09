# ParseException Constructor (String, Int32, Int32, Exception)
 

Initializes a new instance of the <a href="T_MimeKit_ParseException">ParseException</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ParseException(
	string message,
	int tokenIndex,
	int errorIndex,
	Exception innerException
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message.</dd><dt>tokenIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The byte offset of the token.</dd><dt>errorIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The byte offset of the error.</dd><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The inner exception.</dd></dl>

## Remarks
Creates a new <a href="T_MimeKit_ParseException">ParseException</a>.

## See Also


#### Reference
<a href="T_MimeKit_ParseException">ParseException Class</a><br /><a href="Overload_MimeKit_ParseException__ctor">ParseException Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />