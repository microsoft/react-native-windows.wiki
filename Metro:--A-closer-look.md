### Overview
In this article we go into deeper details about how the Metro bundler works and how we have customized Metro for react-native-windows.

### What is Metro?
Metro is an npm package installed along with react-native.  See: https://facebook.github.io/metro/

Metro is a node.js application and is invoked by the react-native CLI.

Metro produces javascript "bundles".  What is a bundle?  Simply put, a bundle is just a large file containing the javascript code required to run your react-native application.  The bundle can be packaged directly into the javascript engine running in-process, or alternatively can be served up by Metro via an http request, this is used in development/debugging scenarios.

### Customization for react-native-windows
To understand how we customize Metro for react-native-windows, we must first understand an important detail of out-of-tree platforms.  