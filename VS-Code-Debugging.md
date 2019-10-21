### Note:  These instructions are temporary workarounds with manual steps.  We have plans to enable VS Code debugging through the "normal" workflow, but this isn't working yet.

If you follow these steps you can use VS Code to debug the javascript for your react-native-windows app.  This is a better experience than debugging in the Chrome debugger.
### Installation
* Launch VS Code in your app directory
* Install the React Native Tools plugin.  See:  https://www.youtube.com/watch?v=_srHOd6EFQ0
### Configuration
Add the "Attach to Packager" configuration to your launch.json by doing the following:
	
* Hit the Debug button, notice the Debug toolbar has "No Configurations".  Hit the drop down arrow and select Add Configuration…
![](https://user-images.githubusercontent.com/33470154/61091349-b413f580-a3f6-11e9-90a1-e399c19e29cf.png)
* Now that you have a .vscode directory and launch.json (from the previous step), add the "Attach to Packager" configuration, by copying/pasting this into launch.json:

<br/> 
<code> 
{<br/>
            "name": "Attach to packager",<br/>
            "program": "${workspaceRoot}/.vscode/launchReactNative.js",<br/>
            "type": "reactnative",<br/>
            "request": "attach",<br/>
            "sourceMaps": true,<br/>
            "outDir": "${workspaceRoot}/.vscode/.react"<br/>
 },<br/>
</code>

![image](https://user-images.githubusercontent.com/33470154/61091366-c3933e80-a3f6-11e9-993b-c6a478d66b37.png)

### Launch and connect to the packager
* From your command-prompt, launch the packager from your app directory by running react-native start
* In VS Code, select "Attach to Packager" from the Debug drop-down and hit the green arrow to launch it.  If this is successful you'll see this logged in the Debug Console:
		Starting debugger app worker.
		Established a connection with the Proxy (Packager) to the React Native application
		

![image](https://user-images.githubusercontent.com/33470154/61091374-c8f08900-a3f6-11e9-8a46-b084dd63dd1b.png)
### Hack your client code to turn on Web Debugging
* Open your app solution in Visual Studio and change the ReactInstanceSettings.UseWebDebugger property to true to turn on Web Debugging:
	In D:\<your app>\node_modules\react-native-windows\include\ReactUWP\IReactInstance.h (around line 30):
		struct ReactInstanceSettings {
		  bool UseWebDebugger{true};
*Launch your app.  It should connect to the debugger running inside VS Code
	
You can now set breakpoints in your javascript inside VS Code and use the VS Code debugger!
