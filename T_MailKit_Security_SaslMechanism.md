# SaslMechanism Class
 

A SASL authentication mechanism.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.Security.SaslMechanism<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public abstract class SaslMechanism
```

The SaslMechanism type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Security_SaslMechanism__ctor">SaslMechanism</a></td><td>
Initializes a new instance of the SaslMechanism class.</td></tr></table>&nbsp;
<a href="#saslmechanism-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanism_Credentials">Credentials</a></td><td>
Gets the user's credentials.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanism_IsAuthenticated">IsAuthenticated</a></td><td>
Gets or sets whether the SASL mechanism has finished authenticating.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanism_MechanismName">MechanismName</a></td><td>
Gets the name of the mechanism.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanism_SupportsInitialResponse">SupportsInitialResponse</a></td><td>
Gets whether or not the mechanism supports an initial response (SASL-IR).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanism_Uri">Uri</a></td><td>
Gets or sets the URI of the service.</td></tr></table>&nbsp;
<a href="#saslmechanism-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Security_SaslMechanism_Challenge_1">Challenge(String)</a></td><td>
Decodes the base64-encoded server challenge and returns the next challenge response encoded in base64.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Security_SaslMechanism_Challenge">Challenge(Byte[], Int32, Int32)</a></td><td>
Parses the server's challenge token and returns the next challenge response.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Security_SaslMechanism_Create">Create(String, Uri, ICredentials)</a></td><td>
Create an instance of the specified SASL mechanism using the uri and credentials.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Security_SaslMechanism_Create_1">Create(String, Uri, Encoding, ICredentials)</a></td><td>
Create an instance of the specified SASL mechanism using the uri and credentials.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Security_SaslMechanism_IsSupported">IsSupported</a></td><td>
Determines if the specified SASL mechanism is supported by MailKit.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Security_SaslMechanism_Reset">Reset</a></td><td>
Resets the state of the SASL mechanism.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Security_SaslMechanism_SaslPrep">SaslPrep</a></td><td>
Prepares the user name or password string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#saslmechanism-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Security_SaslMechanism_AuthMechanismRank">AuthMechanismRank</a></td><td>
The supported authentication mechanisms in order of strongest to weakest.</td></tr></table>&nbsp;
<a href="#saslmechanism-class">Back to Top</a>

## Remarks
Authenticating via a SASL mechanism may be a multi-step process. To determine if the mechanism has completed the necessary steps to authentication, check the <a href="P_MailKit_Security_SaslMechanism_IsAuthenticated">IsAuthenticated</a> after each call to <a href="M_MailKit_Security_SaslMechanism_Challenge_1">Challenge(String)</a>.

## See Also


#### Reference
<a href="N_MailKit_Security">MailKit.Security Namespace</a><br />

## Inheritance Hierarchy<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.Security.SaslMechanism<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Security_SaslMechanismCramMd5">MailKit.Security.SaslMechanismCramMd5</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Security_SaslMechanismDigestMd5">MailKit.Security.SaslMechanismDigestMd5</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Security_SaslMechanismLogin">MailKit.Security.SaslMechanismLogin</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Security_SaslMechanismNtlm">MailKit.Security.SaslMechanismNtlm</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Security_SaslMechanismOAuth2">MailKit.Security.SaslMechanismOAuth2</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Security_SaslMechanismPlain">MailKit.Security.SaslMechanismPlain</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Security_SaslMechanismScramBase">MailKit.Security.SaslMechanismScramBase</a><br />