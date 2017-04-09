# DecoderFilter.Create Method (ContentEncoding)
 

Create a filter that will decode the specified encoding.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static IMimeFilter Create(
	ContentEncoding encoding
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="T_MimeKit_ContentEncoding">MimeKit.ContentEncoding</a><br />The encoding to create a filter for.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_IO_Filters_IMimeFilter">IMimeFilter</a><br />A new decoder filter.

## Remarks
Creates a new <a href="T_MimeKit_IO_Filters_DecoderFilter">DecoderFilter</a> for the specified encoding.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_DecoderFilter">DecoderFilter Class</a><br /><a href="Overload_MimeKit_IO_Filters_DecoderFilter_Create">Create Overload</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />