### Overview
In this article we go into deeper details about how the Metro bundler works and how we have customized Metro for react-native-windows.

### What is Metro and what are bundles?
Metro is an npm package installed along with react-native.  See: https://facebook.github.io/metro/

Metro is a node.js application and is invoked by the react-native CLI.

Metro produces javascript "bundles".  What is a bundle?  Simply put, a bundle is just a large file containing the javascript code required to run the javascript portion of your react-native application.  

A bundle can be packaged directly into your application as a resource (aka an "offline bundle"), or alternatively can be served up by Metro via an http request, which is the normal flow during app development.  This is how fast refresh does its magic - a patched bundle can be served up by Metro via another http request when the javascript for the app changes.

In addition a bundle can be loaded into a javascript engine running out-of-process.  TBD describe web debugging and also talk about turbo modules and the need to move to direct debugging.

### Example flow of creating a bundle
To create a bundle, you run the react-native CLI with the bundle command.  TBD document params, show example

### Customization of metro configuration for react-native-windows
To understand how we customize the metro configuration for react-native-windows, you must first understand an important detail of out-of-tree platforms:  _platform-specific javascript overrides_.  

**What is an override and how does it work?**  
react-native-windows is built on top of react-native and shares most of the react-native javascript code.  However, some of this code was written with only android/ios in mind and won't work on windows without some changes.  There are also cases where windows has functionality that hasn't made it back upstream yet.  This is where platform overrides come in.  It's expected that the out-of-tree platform may have to override portions of the javascript, this is done simply by making a platform-specific override file for a given javascript file.  Metro will use the override in place of the original file when creating bundles.  The overridden file has a naming convention of foo.platform.js, where platform is the name of the out-of-tree platform (eg windows).  For example, we override Alert.js with Alert.windows.js.

Now for the fun part - getting Metro to pick up the platform override when creating a bundle.  There are two parts to this:
1. When a bundle is being requested, the platform is supplied as a parameter to Metro.  This is how Metro knows what overrides to use.  Using Alert.js as an example, if the app uses the Alert module, and a bundle is requested with platform = windows, Metro will bundle Alert.windows.js instead of Alert.js.
2. The override file must be located in the same directory as the file it is overriding.  This requirement makes life simpler for the resolver.  However this requirement has a very important implication for react-native-windows.  The windows overrides don't get published to the react-native npm registry, as they aren't part of react-native.  Thus they wont' be present in node_modules/react-native when an app installs react-native.  So how do we get windows overrides installed to the same directory?  The answer is _we publish a copy of all of the react-native javascript along with react-native-windows_.  To give you an idea of the full ramifications of this, here's a picture of the directory structure for a sample app that has react-native-windows installed to d:\  
>myAwesomeApp  
>>node_modules  
>>>react-native  
>>>>(all of react-native, including JS, ios/android native code)  

>>>react-native-windows  
>>>>(all of react-native (JS only), plus windows overrides)  

**Metro resolver magic**  
Because of the custom install configuration described above, we need Metro to look for all of react-native 