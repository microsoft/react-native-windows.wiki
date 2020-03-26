## Troubleshooting issues with the metro bundler/npm

### Common Problem #1:  Haste module collisions
Haste collisions typically occur when you have accidentally installed two different versions of the same package.  When this happens, you'll see an error with "Haste module naming collision:".  To troubleshoot this, you'll need to find out where the module is being imported from.   
**Tips**  
1. The "yarn why fooBarPackage" command can be super useful for debugging this - it shows you where in the dependency graph a given package is being brought in from, and you can use this to determine why it's being used more than once.  
2. In metro.config.js there is a "blacklistRE" property which tells metro to exclude a given pattern.  See https://facebook.github.io/metro/docs/configuration/ for more info.  You can use this property to purposely exclude a directory if necessary.  See https://stackoverflow.com/questions/41813211/how-to-make-react-native-packager-ignore-certain-directories for an example.
