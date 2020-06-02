### Overview
In this article we go into deeper details about how the Metro bundler works and how we have customized Metro for react-native-windows.

### What is Metro and what are bundles?
Metro is an npm package installed along with react-native.  See: https://facebook.github.io/metro/

Metro is a node.js application and is invoked by the react-native CLI.

Metro produces javascript "bundles".  What is a bundle?  Simply put, a bundle is just a large file containing the javascript code required to run the javascript portion of your react-native application.  A bundle can be packaged directly into your application as a resource, or alternatively can be served up by Metro via an http request, which is a key part of how fast refresh does its magic.  In addition a bundle can be loaded into a javascript engine running out-of-process

### Customization of metro config for react-native-windows
To understand how we customize the metro configuration for react-native-windows, you must first understand an important detail of out-of-tree platforms:  _javascript overrides_.  

**What is an override and how does it work?**  
react-native-windows is built on top of react-native and shares most of the react-native javascript.  However, react-native wasn't designed with a formal extensibility model, instead it's expected that the out-of-tree platform may have to override portions of the javascript, this is done simply by making a platform-specific override file for a given javascript file.  Here's an example:  
d:\myAwesomeApp\node_modules\react-native\
