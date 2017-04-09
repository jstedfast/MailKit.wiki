# MimePart.VerifyContentMd5 Method 
 

Verifies the Content-Md5 value against an independently computed md5sum.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool VerifyContentMd5()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if content MD5 checksum was verified, `false` otherwise.

## Remarks
Computes the MD5 checksum of the MIME content and compares it with the value in the Content-MD5 header, returning `true` if and only if the values match.

## See Also


#### Reference
<a href="T_MimeKit_MimePart">MimePart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />