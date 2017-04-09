# MessageIdList.ToString Method 
 

Returns a string representation of the list of Message-Ids.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override string ToString()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string representing the <a href="T_MimeKit_MessageIdList">MessageIdList</a>.

## Remarks

Each Message-Id will be surrounded by angle brackets.

If there are multiple Message-Ids in the list, they will be separated by whitespace.


## See Also


#### Reference
<a href="T_MimeKit_MessageIdList">MessageIdList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />