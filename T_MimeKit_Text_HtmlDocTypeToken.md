# HtmlDocTypeToken Class
 

An HTML DOCTYPE token.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_Text_HtmlToken">MimeKit.Text.HtmlToken</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Text.HtmlDocTypeToken<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class HtmlDocTypeToken : HtmlToken
```

The HtmlDocTypeToken type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_HtmlDocTypeToken__ctor">HtmlDocTypeToken</a></td><td>
Initializes a new instance of the HtmlDocTypeToken class.</td></tr></table>&nbsp;
<a href="#htmldoctypetoken-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlDocTypeToken_ForceQuirksMode">ForceQuirksMode</a></td><td>
Get whether or not quirks-mode should be forced.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlToken_Kind">Kind</a></td><td>
Get the kind of HTML token that this object represents.
 (Inherited from <a href="T_MimeKit_Text_HtmlToken">HtmlToken</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlDocTypeToken_Name">Name</a></td><td>
Get or set the DOCTYPE name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlDocTypeToken_PublicIdentifier">PublicIdentifier</a></td><td>
Get or set the public identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlDocTypeToken_PublicKeyword">PublicKeyword</a></td><td>
Get the public keyword that was used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlDocTypeToken_SystemIdentifier">SystemIdentifier</a></td><td>
Get or set the system identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlDocTypeToken_SystemKeyword">SystemKeyword</a></td><td>
Get the system keyword that was used.</td></tr></table>&nbsp;
<a href="#htmldoctypetoken-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_HtmlToken_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MimeKit_Text_HtmlToken">HtmlToken</a>.
 (Inherited from <a href="T_MimeKit_Text_HtmlToken">HtmlToken</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_HtmlDocTypeToken_WriteTo">WriteTo</a></td><td>
Write the DOCTYPE tag to a <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>.
 (Overrides <a href="M_MimeKit_Text_HtmlToken_WriteTo">HtmlToken.WriteTo(TextWriter)</a>.)</td></tr></table>&nbsp;
<a href="#htmldoctypetoken-class">Back to Top</a>

## Remarks
An HTML DOCTYPE token.

## See Also


#### Reference
<a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />