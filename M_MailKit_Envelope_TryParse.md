# Envelope.TryParse Method 
 

Tries to parse the given text into a new <a href="T_MailKit_Envelope">Envelope</a> instance.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	string text,
	out Envelope envelope
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to parse.</dd><dt>envelope</dt><dd>Type: <a href="T_MailKit_Envelope">MailKit.Envelope</a><br />The parsed envelope.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the envelope was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr></table>

## Remarks

Parses an Envelope value from the specified text.
&nbsp;<table><tr><th>![Caution](media/AlertCaution.png) Caution</th></tr><tr><td>This syntax, while similar to IMAP's ENVELOPE syntax, is not completely compatible.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Envelope">Envelope Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />