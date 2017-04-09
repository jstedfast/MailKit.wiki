# UniqueId Structure
 

A unique identifier.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public struct UniqueId : IComparable<UniqueId>, 
	IEquatable<UniqueId>
```

The UniqueId type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueId__ctor">UniqueId(UInt32)</a></td><td>
Initializes a new instance of the UniqueId struct.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueId__ctor_1">UniqueId(UInt32, UInt32)</a></td><td>
Initializes a new instance of the UniqueId struct.</td></tr></table>&nbsp;
<a href="#uniqueid-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueId_Id">Id</a></td><td>
Gets the identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueId_IsValid">IsValid</a></td><td>
Gets whether or not the unique identifier is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueId_Validity">Validity</a></td><td>
Gets the validity, if non-zero.</td></tr></table>&nbsp;
<a href="#uniqueid-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueId_CompareTo">CompareTo</a></td><td>
Compares two UniqueId objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueId_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current UniqueId.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueId_Equals">Equals(UniqueId)</a></td><td>
Determines whether the specified UniqueId is equal to the current UniqueId.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueId_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for a UniqueId object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_Parse">Parse(String)</a></td><td>
Parse a unique identifier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_Parse_1">Parse(String, UInt32)</a></td><td>
Parse a unique identifier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueId_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current UniqueId.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_TryParse">TryParse(String, UniqueId)</a></td><td>
Attempt to parse a unique identifier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_TryParse_1">TryParse(String, UInt32, UniqueId)</a></td><td>
Attempt to parse a unique identifier.</td></tr></table>&nbsp;
<a href="#uniqueid-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_op_Equality">Equality</a></td><td>
Determines whether two unique identifiers are equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_op_GreaterThan">GreaterThan</a></td><td>
Determines whether one unique identifier is greater than another unique identifier.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether one unique identifier is greater than or equal to another unique identifier.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_op_Inequality">Inequality</a></td><td>
Determines whether two unique identifiers are not equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_op_LessThan">LessThan</a></td><td>
Determines whether one unique identifier is less than another unique identifier.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueId_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether one unique identifier is less than or equal to another unique identifier.</td></tr></table>&nbsp;
<a href="#uniqueid-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_UniqueId_Invalid">Invalid</a></td><td>
The invalid UniqueId value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_UniqueId_MaxValue">MaxValue</a></td><td>
The maximum UniqueId value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_UniqueId_MinValue">MinValue</a></td><td>
The minimum UniqueId value.</td></tr></table>&nbsp;
<a href="#uniqueid-structure">Back to Top</a>

## Remarks
Represents a unique identifier for messages in a <a href="T_MailKit_IMailFolder">IMailFolder</a>.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />