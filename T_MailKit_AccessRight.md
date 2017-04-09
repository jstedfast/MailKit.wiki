# AccessRight Structure
 

An individual Access Right to be used with ACLs.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public struct AccessRight : IEquatable<AccessRight>
```

The AccessRight type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRight__ctor">AccessRight</a></td><td>
Initializes a new instance of the AccessRight struct.</td></tr></table>&nbsp;
<a href="#accessright-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRight_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current AccessRight.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRight_Equals">Equals(AccessRight)</a></td><td>
Determines whether the specified AccessRight is equal to the current AccessRight.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRight_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for a AccessRight object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRight_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current AccessRight.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#accessright-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_AccessRight_op_Equality">Equality</a></td><td>
Determines whether two access rights are equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_AccessRight_op_Inequality">Inequality</a></td><td>
Determines whether two access rights are not equal.</td></tr></table>&nbsp;
<a href="#accessright-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_Administer">Administer</a></td><td>
The access right for administering the ACLs of a folder.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_AppendMessages">AppendMessages</a></td><td>
The access right allowing messages to be appended or copied into the folder.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_CreateFolder">CreateFolder</a></td><td>
The access right allowing subfolders to be created.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_DeleteFolder">DeleteFolder</a></td><td>
The access right for deleting a folder and/or its subfolders.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_ExpungeFolder">ExpungeFolder</a></td><td>
The access right for expunging deleted messages in a folder.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_LookupFolder">LookupFolder</a></td><td>
The access right for folder lookups.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_OpenFolder">OpenFolder</a></td><td>
The access right for opening a folder and getting the status.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MailKit_AccessRight_Right">Right</a></td><td>
The character representing the particular access right.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_SetMessageDeleted">SetMessageDeleted</a></td><td>
The access right for adding or removing the Deleted flag to messages within a folder.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_SetMessageFlags">SetMessageFlags</a></td><td>
The access right for adding or removing flags (other than Seen and Deleted) on messages in a folder.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_AccessRight_SetMessageSeen">SetMessageSeen</a></td><td>
The access right for adding or removing the Seen flag on messages in the folder.</td></tr></table>&nbsp;
<a href="#accessright-structure">Back to Top</a>

## Remarks

An individual Access Right meant to be used with <a href="T_MailKit_AccessControlList">AccessControlList</a>.

For more information on what rights are available, see https://tools.ietf.org/html/rfc4314#section-2.1


## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />