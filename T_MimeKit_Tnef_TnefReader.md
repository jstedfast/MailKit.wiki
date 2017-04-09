# TnefReader Class
 

A TNEF reader.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Tnef.TnefReader<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class TnefReader : IDisposable
```

The TnefReader type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefReader__ctor">TnefReader(Stream)</a></td><td>
Initializes a new instance of the TnefReader class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefReader__ctor_1">TnefReader(Stream, Int32, TnefComplianceMode)</a></td><td>
Initializes a new instance of the TnefReader class.</td></tr></table>&nbsp;
<a href="#tnefreader-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_AttachmentKey">AttachmentKey</a></td><td>
Gets the attachment key value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_AttributeLevel">AttributeLevel</a></td><td>
Gets the current attribute's level.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_AttributeRawValueLength">AttributeRawValueLength</a></td><td>
Gets the length of the current attribute's raw value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_AttributeRawValueStreamOffset">AttributeRawValueStreamOffset</a></td><td>
Gets the stream offset of the current attribute's raw value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_AttributeTag">AttributeTag</a></td><td>
Gets the current attribute's tag.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_ComplianceMode">ComplianceMode</a></td><td>
Gets the compliance mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_ComplianceStatus">ComplianceStatus</a></td><td>
Gets the current compliance status of the TNEF stream.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_MessageCodepage">MessageCodepage</a></td><td>
Gets the message codepage.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_StreamOffset">StreamOffset</a></td><td>
Gets the current stream offset.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_TnefPropertyReader">TnefPropertyReader</a></td><td>
Gets the TNEF property reader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefReader_TnefVersion">TnefVersion</a></td><td>
Gets the TNEF version.</td></tr></table>&nbsp;
<a href="#tnefreader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefReader_Close">Close</a></td><td>
Closes the TNEF reader and the underlying stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefReader_Dispose">Dispose()</a></td><td>
Releases all resource used by the TnefReader object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Tnef_TnefReader_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the TnefReader and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Tnef_TnefReader_Finalize">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the TnefReader is reclaimed by garbage collection.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefReader_ReadAttributeRawValue">ReadAttributeRawValue</a></td><td>
Reads the raw attribute value data from the underlying TNEF stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefReader_ReadNextAttribute">ReadNextAttribute</a></td><td>
Advances to the next attribute in the TNEF stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefReader_ResetComplianceStatus">ResetComplianceStatus</a></td><td>
Resets the compliance status.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#tnefreader-class">Back to Top</a>

## Remarks
A TNEF reader.

## See Also


#### Reference
<a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />