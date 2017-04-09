# Getting Started

This topic contains the following sections:
&nbsp;<ul><li><a href="#adding-mailkit-to-your-project-via-nuget">Adding MailKit to your project via NuGet</a></li>&nbsp;
<li><a href="#building-mailkit-from-source">Building MailKit from Source</a></li>&nbsp;
<li><a href="#see-also">See Also</a></li></ul>

## Adding MailKit to your project via NuGet

In **Visual Studio**'s <a href="http://docs.nuget.org/docs/start-here/using-the-package-manager-console">Package Manager Console</a>, simply enter the following command:



			`Install-Package MailKit`
		



## Building MailKit from Source

First, you'll need to clone **MailKit** from the <a href="https://github.com/jstedfast">GitHub</a> repository:



			`git clone https://github.com/jstedfast/MailKit.git`
		


Then, since **MailKit** makes use of git submodules, you will need to initialize and update the submodules using the following command from within the **MailKit** directory:



			`git submodule update --init --recursive`
		


In the top-level **MailKit** source directory, there are several solution files:
&nbsp;<ul><li>
**MailKit.sln** includes projects for .NET 4.0, .NET 4.5, Xamarin.Android, Xamarin.iOS, and the unit tests.</li><li>
**MailKit.Mobile.sln** just includes the Xamarin.Android and Xamarin.iOS projects.</li><li>
**MailKit.Net45.sln** includes the .NET 4.5 project as well as the unit tests.</li><li>
**MailKit.Net40.sln** just includes the .NET 4.0 project.</li></ul>&nbsp;
If you don't have the Xamarin products, you'll probably want to open the **MailKit.Net45.sln** instead of **MailKit.sln**.


Once you've opened the appropriate **MailKit** solution file in either **Xamarin Studio** or **Visual Studio** (either will work), you can simply choose the Debug or Release build configuration and then build.



## See Also


#### Other Resources
<a href="Creating-Messages">Creating-Messages</a><br /><a href="Parsing-Messages">Parsing-Messages</a><br /><a href="Working-With-Messages">Working-With-Messages</a><br />