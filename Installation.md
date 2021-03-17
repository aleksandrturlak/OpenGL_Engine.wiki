If you want to install this.

* Download zip archive and unzip it.
* Cut folders [Doom,SandBox,Libs,Includes,vendor,premake5.lua,premake5.exe] and paste it in a new folder where your visual studio repositories are.
* Run premake5.exe via console cmd.exe as premake5.exe vs20(your visual studio version).
* Open DoomEngine.sln, set SandBox as StartUp project.
* Build it twice, first time there will be an error due to non-existent folders.
* If it didn't run, you need to install OpenAl, run OpenAlInst.exe in Solution folder.
