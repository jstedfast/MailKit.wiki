# DecoderFilter Class
 

A filter for decoding MIME content.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeKit.IO.Filters.MimeFilterBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.IO.Filters.DecoderFilter<br />
**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class DecoderFilter : MimeFilterBase
```

The DecoderFilter type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_Filters_DecoderFilter__ctor">DecoderFilter</a></td><td>
Initializes a new instance of the DecoderFilter class.</td></tr></table>&nbsp;
<a href="#decoderfilter-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_Filters_DecoderFilter_Decoder">Decoder</a></td><td>
Gets the decoder used by this filter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_Filters_DecoderFilter_Encoding">Encoding</a></td><td>
Gets the encoding.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_IO_Filters_MimeFilterBase_OutputBuffer">OutputBuffer</a></td><td>
Gets the output buffer.
 (Inherited from <a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase</a>.)</td></tr></table>&nbsp;
<a href="#decoderfilter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_IO_Filters_DecoderFilter_Create_1">Create(String)</a></td><td>
Create a filter that will decode the specified encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_IO_Filters_DecoderFilter_Create">Create(ContentEncoding)</a></td><td>
Create a filter that will decode the specified encoding.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_EnsureOutputSize">EnsureOutputSize</a></td><td>
Ensures that the output buffer is greater than or equal to the specified size.
 (Inherited from <a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_Filter">Filter(Byte[], Int32, Int32, Int32, Int32)</a></td><td>
Filters the specified input.
 (Inherited from <a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_IO_Filters_DecoderFilter_Filter">Filter(Byte[], Int32, Int32, Int32, Int32, Boolean)</a></td><td>
Filter the specified input.
 (Overrides <a href="M_MimeKit_IO_Filters_MimeFilterBase_Filter_1">MimeFilterBase.Filter(Byte[], Int32, Int32, Int32, Int32, Boolean)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_Flush">Flush</a></td><td>
Filters the specified input, flushing all internally buffered data to the output.
 (Inherited from <a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_Filters_DecoderFilter_Reset">Reset</a></td><td>
Resets the filter.
 (Overrides <a href="M_MimeKit_IO_Filters_MimeFilterBase_Reset">MimeFilterBase.Reset()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_SaveRemainingInput">SaveRemainingInput</a></td><td>
Saves the remaining input for the next round of processing.
 (Inherited from <a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#decoderfilter-class">Back to Top</a>

## Remarks
Uses a <a href="T_MimeKit_Encodings_IMimeDecoder">IMimeDecoder</a> to incrementally decode data.

## See Also


#### Reference
<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />