This living doc deep-dives into the details of how Metro works and how RN4W uses it.

Goals:

*Understand how to debug into the code that runs when you do a react-native start.  Surprisingly difficult!

To debug metro in VS Code:
Add this to your launch.json:
```
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "start metro",
            "program": "${workspaceRoot}/node_modules/react-native/cli.js",
            "args": ["start"],
            "stopOnEntry": true,
            "autoAttachChildProcesses": true
          }
      ]
```

tl-dr:
the 'start' command is defined here:
node_modules\@react-native-community\cli\build\commands\server\server.js:
var _default = {
  name: 'start',
  func: _runServer.default,
...
This guy gets required as a result of D:\hellovnext\node_modules\react-native\cli.js being required (this happens very early in the launch of the CLI).
The magic place where all react-native commands are spawned from is here:  D:\hellovnext\node_modules\@react-native-community\cli\build\cliEntry.js:
async function setupAndRun() {
...
  _commander().default.parse(process.argv);
Yes it's confusing - the call to parse is actually RUNNING the command.  And running the command may be asynchronous (as it is in the case of react-native start).
The parse command itself is also confusing.  In the case of react-native start the callstack looks like this:

runServer (d:\hellovnext\node_modules\@react-native-community\cli\build\commands\server\runServer.js:79)
handleAction (d:\hellovnext\node_modules\@react-native-community\cli\build\cliEntry.js:160)
listener (d:\hellovnext\node_modules\commander\index.js:315)
emit (events.js:198)
Command.parseArgs (d:\hellovnext\node_modules\commander\index.js:651)
Command.parse (d:\hellovnext\node_modules\commander\index.js:474)
setupAndRun (d:\hellovnext\node_modules\@react-native-community\cli\build\cliEntry.js:210)
run (d:\hellovnext\node_modules\@react-native-community\cli\build\cliEntry.js:173)
(anonymous function) (c:\Users\kmelmon.REDMOND\AppData\Roaming\npm\node_modules\react-native-cli\index.js:117)
Module._compile (loader.js:775)
Module._extensions..js (loader.js:789)
Module.load (loader.js:653)
tryModuleLoad (loader.js:593)
Module._load (loader.js:585)
Module.runMain (loader.js:831)
startup (node.js:283)
bootstrapNodeJSCore (node.js:623)

The code to emit and the listener are weird, so debugging it feels very unnatural.  Finding where the start command is defined (in @react-native-community\cli\build\commands\server\server.js) was key - and this hinges on following the require chain.

More learnings about cosmiconfig:
It searches 3 ways:
1) it searches for a <module> property in package.json
2) it searches for a .modulesrc file
3) it searches for a <module>.config.js file

Options:  There are a bunch of options you can use with react-native start:  From @react-native-community\cli\build\commands\server\server.js:
  options: [{
    name: '--port [number]',
    parse: val => Number(val)
  }, {
    name: '--host [string]',
    default: ''
  }, {
    name: '--projectRoot [path]',
    description: 'Path to a custom project root',
    parse: val => _path().default.resolve(val)
  }, {
    name: '--watchFolders [list]',
    description: 'Specify any additional folders to be added to the watch list',
    parse: val => val.split(',').map(folder => _path().default.resolve(folder))
  }, {
    name: '--assetPlugins [list]',
    description: 'Specify any additional asset plugins to be used by the packager by full filepath',
    parse: val => val.split(',')
  }, {
    name: '--assetExts [list]',
    description: 'Specify any additional asset extensions to be used by the packager',
    parse: val => val.split(',')
  }, {
    name: '--sourceExts [list]',
    description: 'Specify any additional source extensions to be used by the packager',
    parse: val => val.split(',')
  }, {
    name: '--platforms [list]',
    description: 'Specify any additional platforms to be used by the packager',
    parse: val => val.split(',')
  }, {
    name: '--providesModuleNodeModules [list]',
    description: 'Specify any npm packages that import dependencies with providesModule',
    parse: val => val.split(',')
  }, {
    name: '--max-workers [number]',
    description: 'Specifies the maximum number of workers the worker-pool ' + 'will spawn for transforming files. This defaults to the number of the ' + 'cores available on your machine.',
    parse: workers => Number(workers)
  }, {
    name: '--transformer [string]',
    description: 'Specify a custom transformer to be used'
  }, {
    name: '--reset-cache, --resetCache',
    description: 'Removes cached files'
  }, {
    name: '--custom-log-reporter-path, --customLogReporterPath [string]',
    description: 'Path to a JavaScript file that exports a log reporter as a replacement for TerminalReporter'
  }, {
    name: '--verbose',
    description: 'Enables logging'
  }, {
    name: '--https',
    description: 'Enables https connections to the server'
  }, {
    name: '--key [path]',
    description: 'Path to custom SSL key'
  }, {
    name: '--cert [path]',
    description: 'Path to custom SSL cert'
  }, {
    name: '--config [string]',
    description: 'Path to the CLI configuration file',
    parse: val => _path().default.resolve(val)
  }]

Metro Config:
The first thing metro does is loads the config.  Note that since Metro can be used for things other than react-native, the config is generalized.  See: https://facebook.github.io/metro/docs/en/configuration

Here's the default metro config defined by the react-native CLI:
const getDefaultConfig = ctx => {
  const hasteImplPath = _path().default.join(ctx.reactNativePath, 'jest/hasteImpl.js');

  return {
    resolver: {
      resolverMainFields: ['react-native', 'browser', 'main'],
      blacklistRE: getBlacklistRE(),
      platforms: [...ctx.haste.platforms, 'native'],
      providesModuleNodeModules: ctx.haste.providesModuleNodeModules,
      hasteImplModulePath: (0, _fs().existsSync)(hasteImplPath) ? hasteImplPath : undefined
    },
    serializer: {
      getModulesRunBeforeMainModule: () => [require.resolve(_path().default.join(ctx.reactNativePath, 'Libraries/Core/InitializeCore'))],
      getPolyfills: () => require(_path().default.join(ctx.reactNativePath, 'rn-get-polyfills'))()
    },
    server: {
      port: Number(process.env.RCT_METRO_PORT) || 8081
    },
    transformer: {
      babelTransformerPath: require.resolve('metro-react-native-babel-transformer'),
      assetRegistryPath: _path().default.join(ctx.reactNativePath, 'Libraries/Image/AssetRegistry')
    },
    watchFolders: getWatchFolders()
  };
};

RN4W overrides parts of the metro config by supplying a metro.config.js along with the app (the CLI generates this).  Our old friend cosmiconfig loads this override.
Currently our metro.config overrides look like this:
module.exports = {
  resolver: {
    extraNodeModules: {
      // Redirect react-native to react-native-windows
      'react-native': rnwPath,
      'react-native-windows': rnwPath,
    },
    // Include the macos platform in addition to the defaults because the fork includes macos, but doesn't declare it
    platforms: ['ios', 'android', 'windesktop', 'windows', 'web', 'macos'],
    providesModuleNodeModules: ['react-native-windows'],
    // Since there are multiple copies of react-native, we need to ensure that metro only sees one of them
    // This should go in RN 0.61 when haste is removed
    blacklistRE: blacklist([
      new RegExp(
        `${(path.resolve(rnPath) + path.sep).replace(/[/\\\\]/g, '[/\\\\]')}.*`,
      ),

      // This stops "react-native run-windows" from causing the metro server to crash if its already running
      new RegExp(
        `${path
          .resolve(__dirname, 'windows')
          .replace(/[/\\\\]/g, '[/\\\\]')}.*`,
      ),
    ]),
  },
  transformer: {
    getTransformOptions: async () => ({
      transform: {
        experimentalImportSupport: false,
        inlineRequires: false,
      },
    }),
  },
};

The resolver is probably the most interesting for RN4W, as we override a lot of stuff.  The resolver is what tells the packager where to look for files.  From https://facebook.github.io/metro/docs/en/concepts:
"Metro needs to build a graph of all the modules that are required from the entry point. To find which file is required from another file Metro uses a resolver. In reality this stage happens in parallel with the transformation stage."

Starting the http server:
Metro creates an http server, using node's built-in support for http servers, here:  D:\hellovnext\node_modules\metro\src\index.js
exports.runServer =
  /*#__PURE__*/
  (function() {
....
      if (secure) {
        httpServer = https.createServer(
          {
            key: yield readFile(secureKey),
            cert: yield readFile(secureCert)
          },
          serverApp
        );
      } else {
        httpServer = http.createServer(serverApp);
      }

watchman:  This is apparently what watches for file changes and rebuilds a new bundle whenever files change.  Haven't debugged into this.

*What is coming with version 61?  eg is haste actually going away?

*What is a bundle?
-what does it consist of?
-what optimizations exist around this (eg RAMBundle, anything else?)

*How does web debugging work?

*How does hot reload work?

*What are inlinerequires?

