# HtmlTokenizer Class
 

An HTML tokenizer.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Text.HtmlTokenizer<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class HtmlTokenizer
```

The HtmlTokenizer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer__ctor">HtmlTokenizer</a></td><td>
Initializes a new instance of the HtmlTokenizer class.</td></tr></table>&nbsp;
<a href="#htmltokenizer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlTokenizer_DecodeCharacterReferences">DecodeCharacterReferences</a></td><td>
Get or set whether or not the tokenizer should decode character references.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlTokenizer_HtmlNamespace">HtmlNamespace</a></td><td>
Get the current HTML namespace detected by the tokenizer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlTokenizer_LineNumber">LineNumber</a></td><td>
Gets the current line number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlTokenizer_LinePosition">LinePosition</a></td><td>
Gets the current line position.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_HtmlTokenizer_TokenizerState">TokenizerState</a></td><td>
Get the current state of the tokenizer.</td></tr></table>&nbsp;
<a href="#htmltokenizer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer_CreateAttribute">CreateAttribute</a></td><td>
Create an attribute.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer_CreateCDataToken">CreateCDataToken</a></td><td>
Create an HTML character data token.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer_CreateCommentToken">CreateCommentToken</a></td><td>
Create an HTML comment token.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer_CreateDataToken">CreateDataToken</a></td><td>
Create an HTML character data token.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer_CreateDocType">CreateDocType</a></td><td>
Create a DOCTYPE token.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer_CreateScriptDataToken">CreateScriptDataToken</a></td><td>
Create an HTML script data token.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer_CreateTagToken">CreateTagToken</a></td><td>
Create an HTML tag token.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_HtmlTokenizer_ReadNextToken">ReadNextToken</a></td><td>
Reads the next token.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#htmltokenizer-class">Back to Top</a>

## Remarks
Tokenizes HTML text, emitting an <a href="T_MimeKit_Text_HtmlToken">HtmlToken</a> for each token it encounters.

## See Also


#### Reference
<a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />