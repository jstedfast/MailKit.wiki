# MimeFilterBase Class
 

A base implementation for MIME filters.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.IO.Filters.MimeFilterBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract class MimeFilterBase : IMimeFilter
```

The MimeFilterBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase__ctor">MimeFilterBase</a></td><td>
Initializes a new instance of the MimeFilterBase class.</td></tr></table>&nbsp;
<a href="#mimefilterbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MimeKit_IO_Filters_MimeFilterBase_OutputBuffer">OutputBuffer</a></td><td>
Gets the output buffer.</td></tr></table>&nbsp;
<a href="#mimefilterbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_EnsureOutputSize">EnsureOutputSize</a></td><td>
Ensures that the output buffer is greater than or equal to the specified size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_Filter">Filter(Byte[], Int32, Int32, Int32, Int32)</a></td><td>
Filters the specified input.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_Filter_1">Filter(Byte[], Int32, Int32, Int32, Int32, Boolean)</a></td><td>
Filter the specified input.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_Flush">Flush</a></td><td>
Filters the specified input, flushing all internally buffered data to the output.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_Reset">Reset</a></td><td>
Resets the filter.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_IO_Filters_MimeFilterBase_SaveRemainingInput">SaveRemainingInput</a></td><td>
Saves the remaining input for the next round of processing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#mimefilterbase-class">Back to Top</a>

## Remarks
A base implementation for MIME filters.

## See Also


#### Reference
<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />

## Inheritance Hierarchy<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.IO.Filters.MimeFilterBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_IO_Filters_ArmoredFromFilter">MimeKit.IO.Filters.ArmoredFromFilter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_IO_Filters_CharsetFilter">MimeKit.IO.Filters.CharsetFilter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_IO_Filters_DecoderFilter">MimeKit.IO.Filters.DecoderFilter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_IO_Filters_Dos2UnixFilter">MimeKit.IO.Filters.Dos2UnixFilter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_IO_Filters_EncoderFilter">MimeKit.IO.Filters.EncoderFilter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_IO_Filters_TrailingWhitespaceFilter">MimeKit.IO.Filters.TrailingWhitespaceFilter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_IO_Filters_Unix2DosFilter">MimeKit.IO.Filters.Unix2DosFilter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Tnef_RtfCompressedToRtf">MimeKit.Tnef.RtfCompressedToRtf</a><br />