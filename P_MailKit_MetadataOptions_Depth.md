# MetadataOptions.Depth Property 
 

Get or set the depth.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public int Depth { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The depth.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*value* is out of range.</td></tr></table>

## Remarks

When the Depth option is specified, it extends the list of metadata tag values returned by the GetMetadata() call. For each <a href="T_MailKit_MetadataTag">MetadataTag</a> specified in the the GetMetadata() call, the method returns the value of the specified metadata tag (if it exists), plus all metadata tags below the specified entry up to the specified depth.

Three values are allowed for Depth:

`0` - no entries below the specified metadata tag are returned.

`1` - only entries immediately below the specified metadata tag are returned.

<a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_blank">MaxValue</a> - all entries below the specified metadata tag are returned.

Thus, a depth of `1` for a tag entry of `"/a"` will match `"/a"` as well as its children entries (e.g., `"/a/b"`), but will not match grandchildren entries (e.g., `"/a/b/c"`).

If the Depth option is not specified, this is the same as specifying `0`.


## See Also


#### Reference
<a href="T_MailKit_MetadataOptions">MetadataOptions Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />