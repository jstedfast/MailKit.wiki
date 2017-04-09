# ParserOptions Class
 

Parser options as used by <a href="T_MimeKit_MimeParser">MimeParser</a> as well as various Parse and TryParse methods in MimeKit.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.ParserOptions<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class ParserOptions
```

The ParserOptions type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParserOptions__ctor">ParserOptions</a></td><td>
Initializes a new instance of the ParserOptions class.</td></tr></table>&nbsp;
<a href="#parseroptions-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParserOptions_AddressParserComplianceMode">AddressParserComplianceMode</a></td><td>
Gets or sets the compliance mode that should be used when parsing rfc822 addresses.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParserOptions_CharsetEncoding">CharsetEncoding</a></td><td>
Gets or sets the charset encoding to use as a fallback for 8bit headers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParserOptions_ParameterComplianceMode">ParameterComplianceMode</a></td><td>
Gets or sets the compliance mode that should be used when parsing Content-Type and Content-Disposition parameters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParserOptions_RespectContentLength">RespectContentLength</a></td><td>
Gets or sets a value indicating whether the Content-Length value should be respected when parsing mbox streams.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParserOptions_Rfc2047ComplianceMode">Rfc2047ComplianceMode</a></td><td>
Gets or sets the compliance mode that should be used when decoding rfc2047 encoded words.</td></tr></table>&nbsp;
<a href="#parseroptions-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParserOptions_Clone">Clone</a></td><td>
Clones an instance of ParserOptions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParserOptions_RegisterMimeType">RegisterMimeType</a></td><td>
Registers the <a href="T_MimeKit_MimeEntity">MimeEntity</a> subclass for the specified mime-type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#parseroptions-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MimeKit_ParserOptions_Default">Default</a></td><td>
The default parser options.</td></tr></table>&nbsp;
<a href="#parseroptions-class">Back to Top</a>

## Remarks
ParserOptions allows you to change and/or override default parsing options used by methods such as <a href="M_MimeKit_MimeMessage_Load_1">Load(ParserOptions, Stream, CancellationToken)</a> and others.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />