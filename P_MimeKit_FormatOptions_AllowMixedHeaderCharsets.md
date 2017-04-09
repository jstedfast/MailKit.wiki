# FormatOptions.AllowMixedHeaderCharsets Property 
 

Gets or sets whether the formatter should allow mixed charsets in the headers.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool AllowMixedHeaderCharsets { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the formatter should be allowed to use ISO-8859-1 when encoding headers; otherwise, `false`.

## Remarks

When this option is enabled, the MIME formatter will try to use US-ASCII and/or ISO-8859-1 to encode headers when appropriate rather than being forced to use the specified charset for all encoded-word tokens in order to maximize readability.

Unfortunately, mail clients like Outlook and Thunderbird do not treat encoded-word tokens individually and assume that all tokens are encoded using the charset declared in the first encoded-word token despite the specification explicitly stating that each encoded-word token should be treated independently.

The Thunderbird bug can be tracked at <a href="https://bugzilla.mozilla.org/show_bug.cgi?id=317263">https://bugzilla.mozilla.org/show_bug.cgi?id=317263</a>.


## See Also


#### Reference
<a href="T_MimeKit_FormatOptions">FormatOptions Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />