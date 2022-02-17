# Getting Started
Looking to contribute but don't know much about React or Windows development? Start here. 

React Native for Windows combines the React Native framework and native Windows platform (UWP/XAML). As a result familiarity with both is useful. Here are some steps you can take to get acquainted.
- The [XAML Controls Gallery](https://www.microsoft.com/en-us/p/xaml-controls-gallery/9msvh128x2zt?activetab=pivot:overviewtab) app is a great way to see what XAML can do. You can just download the app and play around.
- We've created a peer [React Native Gallery](https://www.microsoft.com/en-us/p/react-native-gallery/9npg0b292h4r?activetab=pivot:overviewtab) app that will show similar controls built with React Native for Windows. Download that and contrast with the XAML Controls Gallery.
- The [blog](https://microsoft.github.io/react-native-windows/blog/) on our website that covers the work we’ve been doing over the past few years. Give it a look to see how this space is evolving.

Looking to learn by writing code? Here are some activities to introduce yourself to the space:
- Experiment with [React.js](https://reactjs.org/)
- Build a React Native app for your phone ([Expo](https://snack.expo.io/) makes this very easy)
- Build a native UWP app for Windows (check out [WinUI](http://aka.ms/winui))
- Use the React Native for Windows tools to build a native Windows app (start [here](https://aka.ms/reactnative))

There are more detailed resources for all of this listed below.

# React.js
- [ReactJS Website & Documentation](https://reactjs.org/docs/getting-started.html)
- [Using React in Visual Studio Code](https://code.visualstudio.com/docs/nodejs/reactjs-tutorial) - Tutorial to build ReactJS web apps using VS Code
- [React.js Getting Started](https://app.pluralsight.com/library/courses/react-js-getting-started/table-of-contents
) (2020 Pluralsight Course) - Fantastic course for interactive learning about React.js<br />*Learn the React way to build rich interactive UIs using both class and function components with React Hooks, and build a game for kids with it.*

## React hooks
- [Using React Hooks](https://app.pluralsight.com/library/courses/using-react-hooks/table-of-contents
) (2021 Pluralsight Course) - Good course for learning the basics of hooks:  `useState`, `useRef`, `useEffect`, `useContext`, `useReducer`, `useCallback`, and `useMemo`<br />*React Hooks bring state and lifecycle events to React Functional Components as well as streamlining code that previously was coupled and complex. Learn techniques for using React Hooks including Redux-like state management with React Context.*

# React Native
- [React Native Website & Documentation](https://reactnative.dev/docs/getting-started.html)
- [React Native for Windows Website & Documentation](https://microsoft.github.io/react-native-windows/)
- [React Native Gallery](https://github.com/microsoft/react-native-gallery) - Gallery app which displays selection of React Native components with Windows support
- [React Native Overview (2021)](https://msit.microsoftstream.com/video/f501a1ff-0400-85a8-785b-f1eb7bb93860) (2021 MSFT Internal) - Starting point for internal MSFT engineers exploring RNW<br />*The goal of this presentation is to get traditional Microsoft engineers up to speed with the core concepts and mechanics of React Native development.*
- [React Native: The Big Picture](https://app.pluralsight.com/library/courses/react-native-big-picture/table-of-contents) (2021 Pluralsight Course) - Fantastic course for getting a strong overview of the React Native space<br />*In this course, you will learn about React Native, it's core features, and why you should choose this technology for your mobile development. Explore the diverse React Native ecosystem and what it has to offer to build cross-platform native apps.*
- [React Native: Getting Started](https://app.pluralsight.com/library/courses/react-native-get-started/table-of-contents) (2021 Pluralsight Course) - Fantastic course for interactive learning about React Native<br />*React Native allows JavaScript developers to leverage their skills to build mobile apps. This course will teach you to use the React Native features and tooling to build a mobile app.*
- [Brown Bag on node module and yarn workspaces](https://msit.microsoftstream.com/video/cea19732-e544-4a95-a0ca-f974894e7b17) (2020 MSFT Internal) - Gives an introduction into the infrastructure of dependency installation for React Native

## React Native Community Modules
- [Official RNW Native Module Documentation](https://microsoft.github.io/react-native-windows/docs/native-modules)
- [React Native Picker](https://github.com/react-native-community/react-native-picker) - Picker is fairly straight forward, useful to review and use as an example for UI community modules
- [React Native Clipboard](https://github.com/react-native-clipboard/clipboard) - Clipboard is fairly straight forward, useful to review and use as an example for non-UI community modules
- [React Native Orientation Locker](https://github.com/wonday/react-native-orientation-locker) - Orientation Locker is useful to review and use as an example for instances of REACT_INIT, REACT_EVENT, and REACT_CONSTANT_PROVIDER
- [React Native - Native Modules: WinDev Design Discussions](https://msit.microsoftstream.com/video/95b7e024-b9db-4992-b9f4-cd5d1010a022) (2020 MSFT Internal) - Gives an overview of how CM work<br />*A discussion about React Native for Windows' Native Modules. AKA how do you get from JavaScript to native C++/C# code when writing a React Native app.*
- [[RNSummit2021] End-to-end of building apps and modules with React Native on Windows](https://msit.microsoftstream.com/video/f945a1ff-0400-94b1-6271-f1eb9308af95) (2021 MSFT Internal) - Shows the process of replacing a cross-platform JS UI component with a native WinUI one on Windows<br />
*Recording of a session from React Native @ Microsoft Summit on April 6, 2021. Source @ https://github.com/jonthysell/ProgressBarApp*

### Testing Community Modules
- [React Native WebView](https://github.com/react-native-community/react-native-webview) - Webview is a more complete CM with tests and CI checks
- [Getting Started with UI Testing and Appium](https://app.pluralsight.com/library/courses/getting-started-ui-testing-appium/table-of-contents) (2020 Pluralsight Course) - Learn how to add windows tests to a CM<br />*This course you will teach you how to write UI Test automation in the programming language you like for applications on iOS, Android, Mac, and Windows including UWP, WPF, and Windows Forms applications using the open source tool Appium.*

# UWP
- [Windows 10 development for absolute beginners](https://channel9.msdn.com/Series/Windows-10-development-for-absolute-beginners)
- [Hosting RNW in a WPF app](https://techcommunity.microsoft.com/t5/windows-dev-appconsult/getting-started-with-react-native-for-windows/ba-p/912093)

# C++
- [C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md)
- [The C++ Resources Network](http://www.cplusplus.com/) - Resource for viewing syntax and documentation
- [Effective Modern C++ by Scott Myers](https://www.oreilly.com/library/view/effective-modern-c/9781491908419/) - For growing your C++ knowledge to Senior level
- [Learn to Program with C++](https://www.pluralsight.com/courses/learn-program-cplusplus) (2020 Pluralsight Course)<br />*If you've never programmed before, and you think you'd like to learn C++, why not learn it first? This course covers what you need to start writing real applications in C++.*