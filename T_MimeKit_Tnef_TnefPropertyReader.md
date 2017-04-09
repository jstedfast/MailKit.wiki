# TnefPropertyReader Class
 

A TNEF property reader.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Tnef.TnefPropertyReader<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class TnefPropertyReader
```

The TnefPropertyReader type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_IsEmbeddedMessage">IsEmbeddedMessage</a></td><td>
Gets a value indicating whether the current property is an embedded TNEF message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_IsMultiValuedProperty">IsMultiValuedProperty</a></td><td>
Gets a value indicating whether or not the current property has multiple values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_IsNamedProperty">IsNamedProperty</a></td><td>
Gets a value indicating whether or not the current property is a named property.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_IsObjectProperty">IsObjectProperty</a></td><td>
Gets a value indicating whether the current property contains object values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_PropertyCount">PropertyCount</a></td><td>
Gets the number of properties available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_PropertyNameId">PropertyNameId</a></td><td>
Gets the property name identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_PropertyTag">PropertyTag</a></td><td>
Gets the property tag.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_RawValueLength">RawValueLength</a></td><td>
Gets the length of the raw value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_RawValueStreamOffset">RawValueStreamOffset</a></td><td>
Gets the raw value stream offset.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_RowCount">RowCount</a></td><td>
Gets the number of table rows available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_ValueCount">ValueCount</a></td><td>
Gets the number of values available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Tnef_TnefPropertyReader_ValueType">ValueType</a></td><td>
Gets the type of the value.</td></tr></table>&nbsp;
<a href="#tnefpropertyreader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_Equals">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current TnefPropertyReader.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_GetEmbeddedMessageReader">GetEmbeddedMessageReader</a></td><td>
Gets the embedded TNEF message reader.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for a TnefPropertyReader object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_GetRawValueReadStream">GetRawValueReadStream</a></td><td>
Gets the raw value of the attribute or property as a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadNextProperty">ReadNextProperty</a></td><td>
Advances to the next MAPI property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadNextRow">ReadNextRow</a></td><td>
Advances to the next table row of properties.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadNextValue">ReadNextValue</a></td><td>
Advances to the next value in the TNEF stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadRawValue">ReadRawValue</a></td><td>
Reads the raw attribute or property value as a sequence of bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadTextValue">ReadTextValue</a></td><td>
Reads the raw attribute or property value as a sequence of unicode characters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValue">ReadValue</a></td><td>
Reads the value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsBoolean">ReadValueAsBoolean</a></td><td>
Reads the value as a boolean.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsBytes">ReadValueAsBytes</a></td><td>
Reads the value as a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsDateTime">ReadValueAsDateTime</a></td><td>
Reads the value as a date and time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsDouble">ReadValueAsDouble</a></td><td>
Reads the value as a double.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsFloat">ReadValueAsFloat</a></td><td>
Reads the value as a float.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsGuid">ReadValueAsGuid</a></td><td>
Reads the value as a GUID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsInt16">ReadValueAsInt16</a></td><td>
Reads the value as a 16-bit integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsInt32">ReadValueAsInt32</a></td><td>
Reads the value as a 32-bit integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsInt64">ReadValueAsInt64</a></td><td>
Reads the value as a 64-bit integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Tnef_TnefPropertyReader_ReadValueAsString">ReadValueAsString</a></td><td>
Reads the value as a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#tnefpropertyreader-class">Back to Top</a>

## Remarks
A TNEF property reader.

## See Also


#### Reference
<a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />