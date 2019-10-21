If you follow these steps you can use VS Code to debug the JavaScript for your react-native-windows app.  This is a better experience than debugging in the Chrome debugger.

### Installation
* Launch VS Code in your app directory
* Install the [React Native Tools](https://marketplace.visualstudio.com/items?itemName=msjsdiag.vscode-react-native) plugin.  See:  https://www.youtube.com/watch?v=_srHOd6EFQ0

### Enable Web Debugging
Before you can start debugging, you need to enable your application to use Web Debugging. You can do this by customizing your React application instance settings in both C++ and C#. 
In C++,
 1. In your application root directory, navigate to `windows/<your application name>/MainPage.cpp`
 2. Find the instance settings declaration `InstanceSettings settings;` in the `MainPage::LoadReact()` method 
 3. Set the `UseWebDebugger` property to true; `settings.UseWebDebugger = true;`.
 
 In C#:
 1. In your application root directory, navigate to `windows/<your application name>/MainPage.xaml.cs`
 2. Find the instance settings declaration `InstanceSettings settings;` in the `LoadReact()` method
 3. Set the `UseWebDebugger` property to true; `settings.UseWebDebugger = true;`.


### Configuration
Hit the Debug button, notice the Debug toolbar has "No Configurations".  Hit the drop down arrow and select "Add Configuration…". This will add a new file: `.vsode\launch.json`. You will need to edit this file and in order to add your debug configuration.
![](https://user-images.githubusercontent.com/33470154/61091349-b413f580-a3f6-11e9-90a1-e399c19e29cf.png)

There are two scenarios in which you can debug a React Native Windows Application with VS Code:
 1. **"Launch"**: In this scenario, VS Code launches the
    application itself and breaks into it in one action. This is the
    easiest scenario because it requires the least amount of steps.
 2. **"Attach to Packager"** scenario: In this scenario, the developer has
    to start the React Native packager, attach the VS Code debugger to
    the packager and then start the application. This scenario is more
    involved than the "Launch" scenario.
We will now look at how we can configure VS Code to debug using either scenario:

#### "Launch" scenario
Copying/pasting this into the `configurations` section of the `launch.json` file:
```
{
    "name": "Debug Windows",
    "cwd": "${workspaceFolder}",
    "type": "reactnative",
    "request": "launch",
    "platform": "windows"
}
```
![Launchjson Launch](https://user-images.githubusercontent.com/11960777/67238250-b2989700-f401-11e9-87d2-03ff2ec21237.jpg)

#### "Attach to Packager" scenario
Copying/pasting this into the `configurations` section of the `launch.json` file:
```
{
    "name": "Attach to packager",
    "cwd": "${workspaceFolder}",
    "type": "reactnative",
    "request": "attach"
}
```
![Launchjson Attach](https://user-images.githubusercontent.com/11960777/67238248-b0ced380-f401-11e9-8e5f-f54fae1ba0a8.jpg)

### Launch and connect to the packager
The steps to launch the application vary based on the two scenarios:

#### "Launch" scenario
* In VS Code, select "Debug Windows" from the Debug drop-down and hit the green arrow to launch it.
![Dropdown Launch](https://user-images.githubusercontent.com/11960777/67238240-af051000-f401-11e9-899e-fadbf0abeeef.jpg)

#### "Attach to Packager" scenario
* From your command-prompt, launch the packager from your app directory by running `react-native start`.
* In VS Code, select "Attach to Packager" from the Debug drop-down and hit the green arrow to launch it.  
![Dropdown Attach](https://user-images.githubusercontent.com/11960777/67238235-ac0a1f80-f401-11e9-8e0e-fa9f9d8c030f.jpg)
* Launch your app.  It should connect to the debugger running inside VS Code

If all is successful you'll see this logged in the Debug Console:
```
Starting debugger app worker.
Established a connection with the Proxy (Packager) to the React Native application
```
You can now set breakpoints in your JavaScript inside VS Code and use the VS Code debugger :tada:!

![Hitting breakpoints in VS Code](https://user-images.githubusercontent.com/11960777/67238227-a9a7c580-f401-11e9-8eca-7ea9da54deef.jpg)