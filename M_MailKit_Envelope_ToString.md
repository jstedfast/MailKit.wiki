# Envelope.ToString Method 
 

Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MailKit_Envelope">Envelope</a>.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override string ToString()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MailKit_Envelope">Envelope</a>.

## Remarks

The returned string can be parsed by <a href="M_MailKit_Envelope_TryParse">TryParse(String, Envelope)</a>.
&nbsp;<table><tr><th>![Caution](media/AlertCaution.png) Caution</th></tr><tr><td>The syntax of the string returned, while similar to IMAP's ENVELOPE syntax, is not completely compatible.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Envelope">Envelope Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />