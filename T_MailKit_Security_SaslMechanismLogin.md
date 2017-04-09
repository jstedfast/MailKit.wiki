# SaslMechanismLogin Class
 

The LOGIN SASL mechanism.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MailKit_Security_SaslMechanism">MailKit.Security.SaslMechanism</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MailKit.Security.SaslMechanismLogin<br />
**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class SaslMechanismLogin : SaslMechanism
```

The SaslMechanismLogin type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Security_SaslMechanismLogin__ctor">SaslMechanismLogin(Uri, ICredentials)</a></td><td>
Initializes a new instance of the SaslMechanismLogin class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Security_SaslMechanismLogin__ctor_1">SaslMechanismLogin(Uri, Encoding, ICredentials)</a></td><td>
Initializes a new instance of the SaslMechanismLogin class.</td></tr></table>&nbsp;
<a href="#saslmechanismlogin-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanism_Credentials">Credentials</a></td><td>
Gets the user's credentials.
 (Inherited from <a href="T_MailKit_Security_SaslMechanism">SaslMechanism</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanism_IsAuthenticated">IsAuthenticated</a></td><td>
Gets or sets whether the SASL mechanism has finished authenticating.
 (Inherited from <a href="T_MailKit_Security_SaslMechanism">SaslMechanism</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanismLogin_MechanismName">MechanismName</a></td><td>
Gets the name of the mechanism.
 (Overrides <a href="P_MailKit_Security_SaslMechanism_MechanismName">SaslMechanism.MechanismName</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanismLogin_SupportsInitialResponse">SupportsInitialResponse</a></td><td>
Gets whether or not the mechanism supports an initial response (SASL-IR).
 (Overrides <a href="P_MailKit_Security_SaslMechanism_SupportsInitialResponse">SaslMechanism.SupportsInitialResponse</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Security_SaslMechanism_Uri">Uri</a></td><td>
Gets or sets the URI of the service.
 (Inherited from <a href="T_MailKit_Security_SaslMechanism">SaslMechanism</a>.)</td></tr></table>&nbsp;
<a href="#saslmechanismlogin-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Security_SaslMechanism_Challenge_1">Challenge(String)</a></td><td>
Decodes the base64-encoded server challenge and returns the next challenge response encoded in base64.
 (Inherited from <a href="T_MailKit_Security_SaslMechanism">SaslMechanism</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Security_SaslMechanismLogin_Challenge">Challenge(Byte[], Int32, Int32)</a></td><td>
Parses the server's challenge token and returns the next challenge response.
 (Overrides <a href="M_MailKit_Security_SaslMechanism_Challenge">SaslMechanism.Challenge(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Security_SaslMechanismLogin_Reset">Reset</a></td><td>
Resets the state of the SASL mechanism.
 (Overrides <a href="M_MailKit_Security_SaslMechanism_Reset">SaslMechanism.Reset()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#saslmechanismlogin-class">Back to Top</a>

## Remarks
The LOGIN SASL mechanism provides little protection over the use of plain-text passwords by obscuring the user name and password within individual base64-encoded blobs and should be avoided unless used in combination with an SSL or TLS connection.

## See Also


#### Reference
<a href="N_MailKit_Security">MailKit.Security Namespace</a><br />