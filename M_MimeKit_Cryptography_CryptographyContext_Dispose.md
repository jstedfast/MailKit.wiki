# CryptographyContext.Dispose Method 
 

Releases all resources used by the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> object.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Dispose()
```


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">IDisposable.Dispose()</a><br />

## Remarks
Call Dispose() when you are finished using the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a>. The Dispose() method leaves the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> in an unusable state. After calling Dispose(), you must release all references to the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> so the garbage collector can reclaim the memory that the <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> was occupying.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext Class</a><br /><a href="Overload_MimeKit_Cryptography_CryptographyContext_Dispose">Dispose Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />