- Run Gallery script ([Manual Steps to Validate Gallery](https://github.com/microsoft/react-native-gallery/wiki/Manual-Validation-Steps-for-RNW-Release))
- Create and run a fresh new app with steps in [current Getting Started docs](https://microsoft.github.io/react-native-windows/docs/next/getting-started)
- Run RNTester script
  - TBD:
    - https://github.com/microsoft/react-native-windows/issues/6227
    - https://github.com/microsoft/react-native-windows/issues/4037

Other Scenarios Not Covered by Automated Testing:
- Test Fast Refresh behavior in both UWP and Xaml Islands scenarios.
- Flyout/Popout launch on old arch and Modal on new arch
- Cross platform apps attempting to use new architecture on iOS and Android and old architecture on Windows.
- Apps with multiple windows.
- Verification that release builds display content (for freshly created apps and apps upgraded from an older version).
- Screen reader, tabbing, and other accessibility scenarios. (Covered later in React Native Gallery accessibility pass, but this is done after the release)
- Theming (dark, light, high contrast). (Covered later in React Native Gallery accessibility pass, but this is done after the release)
- check that web debugging and console.log() work on new app
