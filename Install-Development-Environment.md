## Install Development Environment

- Install [.NET 4.5](http://box.logicpulse.pt/files/private/logicpos/NDP452-KB2901907-x86-x64-AllOS-ENU.exe) _(If not already in system)_

- [Install Visual Studio 2017 Community](https://www.visualstudio.com)

- Install GTK Runtime [others\windowsruntime\gtk-sharp-2.12.22.msi](https://github.com/logicpulse/logicPOS/blob/master/others/windowsruntime/gtk-sharp-2.12.22.msi?raw=true)
	
	- Download [Windows Runtime](http://box.logicpulse.pt/files/private/logicpos/windowsruntime.zip)		
	
	- Copy `libnodoka.dll` (theme engine) to
 
		`"c:\Program Files\GtkSharp\2.12\lib\gtk-2.0\2.10.0\engines\"` _(32bit)_ 


		`"c:\Program Files (x86)\GtkSharp\2.12\lib\gtk-2.0\2.10.0\engines\"` _(64bit)_	

- Open Visual Studio Community 2019

	- Open Solution `logicpos.sln` or Folder Source Folder

	- Rebuild Solution

	- Rebuild Plugins ex `acme.softwarevendor.plugin`

	- Set **logicpos** as Startup Project
	
	- Set application settings on App.config

	- Run **logicpos** project