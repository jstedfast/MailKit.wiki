# MimeUtils Class
 

MIME utility methods.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Utils.MimeUtils<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static class MimeUtils
```

The MimeUtils type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_EnumerateReferences_1">EnumerateReferences(String)</a></td><td>
Enumerates the message-id references such as those that can be found in the In-Reply-To or References header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_EnumerateReferences">EnumerateReferences(Byte[], Int32, Int32)</a></td><td>
Enumerates the message-id references such as those that can be found in the In-Reply-To or References header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_GenerateMessageId">GenerateMessageId()</a></td><td>
Generates a Message-Id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_GenerateMessageId_1">GenerateMessageId(String)</a></td><td>
Generates a Message-Id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_ParseMessageId_1">ParseMessageId(String)</a></td><td>
Parses a Message-Id header value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_ParseMessageId">ParseMessageId(Byte[], Int32, Int32)</a></td><td>
Parses a Message-Id header value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_Quote">Quote</a></td><td>
Quotes the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_TryParse_1">TryParse(String, ContentEncoding)</a></td><td>
Tries to parse the value of a Content-Transfer-Encoding header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_TryParse_2">TryParse(String, Version)</a></td><td>
Tries to parse a version from a header such as Mime-Version.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_TryParse">TryParse(Byte[], Int32, Int32, Version)</a></td><td>
Tries to parse a version from a header such as Mime-Version.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_TryParseVersion_1">TryParseVersion(String, Version)</a></td><td> **Obsolete. **
Tries to parse a version from a header such as Mime-Version.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_TryParseVersion">TryParseVersion(Byte[], Int32, Int32, Version)</a></td><td> **Obsolete. **
Tries to parse a version from a header such as Mime-Version.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Utils_MimeUtils_Unquote">Unquote</a></td><td>
Unquotes the specified text.</td></tr></table>&nbsp;
<a href="#mimeutils-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MimeKit_Utils_MimeUtils_OrdinalIgnoreCase">OrdinalIgnoreCase</a></td><td>
A string comparer that performs a case-insensitive ordinal string comparison.</td></tr></table>&nbsp;
<a href="#mimeutils-class">Back to Top</a>

## Remarks
Various utility methods that don't belong anywhere else.

## See Also


#### Reference
<a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />