# End-to-End Testing (Fabric)
Here is the documentation for the E2E test app for the new Fabric architecture.

For information on our testing progress, see [E2E Testing Progress](https://github.com/microsoft/react-native-windows/issues/11422)

## e2e-test-app-fabric project structure

A test app, test library and test cases are in [`/packages/e2e-test-app-fabric/`](https://github.com/microsoft/react-native-windows/tree/main/packages/e2e-test-app-fabric), and are organized as below.

 - `test` – includes Jest tests using webdriverio
 - `test\__snapshots__` - holds the snapshot files for the Jest Snapshots tests and tree dump tests
 - `windows` – the native win32 app running on the new Fabric architecture
 - `windows\RNTesterApp-Fabric.cpp` - holds the source code for the DumpVisualTree algorithm which dumps information on the visual tree and UIA tree for a particular control.
 - `jest.config.js` – configuration for Jest and WebDriverIO
 - `jest.setup.js` - setup file for Jest

## Running Tests

Make sure you have installed the RNW dependencies. For more information, see [System Requirements](https://microsoft.github.io/react-native-windows/docs/rnw-dependencies). 

**Install [WinAppDriver v1.2.1](https://github.com/microsoft/WinAppDriver/releases/download/v1.2.1/WindowsApplicationDriver_1.2.1.msi)**

This will be automatically done for you if you use the [RNW dependency script](https://microsoft.github.io/react-native-windows/docs/rnw-dependencies) with `rnwDev` as an argument.

The E2E tests assume it is installed in the default location under `C:\Program Files (x86)\Windows Application Driver\WinAppDriver.exe`. If you choose a different path, you will need to specify it in [`/packages/e2e-test-app-fabric/jest.config.js`](../packages/e2e-test-app-fabric/jest.config.js).
```js
module.exports = {
...
  testEnvironmentOptions: {
    ...
    winAppDriverBin: 'D:\\Program Files (x86)\\Windows Application Driver\\WinAppDriver.exe',
  },
};
```
You may also need to install WinAppSDK if it is not already installed on your machine. See [here](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads) to download. 

⚠ Note: If you want to run e2etest, make sure to deploy the test app in Release|x64 from Visual Studio 2022 before running the test command. This is done by loading the RNTesterApp-Fabric solution file in VS 2022 and then deploying it in the Release|x64 config.

**Build the native test app**

> C:\repo\react-native-windows> `cd packages\e2e-test-app-fabric`
>
> C:\repo\react-native-windows\packages\e2e-test-app-fabric> `yarn windows --release --logging --no-launch`

If you want to run the E2E test app, either run via Visual Studio or launch the executable for the app in the `windows\[x86|x64]\[Release|Debug]\RNTesterApp-Fabric directory.

**Running all tests**

⚠ Set your monitor's display scale to 100%. Windows machines often default to 150%. This is needed in order for the component size and offset data match CI.

⚠ Make sure that you use Light mode instead of Dark mode. Otherwise the snapshot comparison will fail because of different RGB colors.

> C:\repo\react-native-windows\packages\e2e-test-app-fabric> `yarn e2etest`

**Running a specific test**

⚠ Only the test filename (without the rest of the path) should be included.
> C:\repo\react-native-windows\packages\e2e-test-app-fabric> `yarn e2etest visitAllPages.test.ts`

**Break on app start**

> C:\repo\react-native-windows\packages\e2e-test-app-fabric> `yarn e2etest:debug visitAllPages.test.ts`

**Update Snapshots**

> C:\repo\react-native-windows\packages\e2e-test-app-fabric> `yarn e2etest:updateSnapshots`

or

Copy the "snapshots" artifact uploaded from a failing PR into the `test\__snapshots__` directory.

⚠ Note if you are seeing unexpected changes in the size/offset data within the snapshots, make sure your monitor's display scale to 100%. Windows machines often default to 150%. This is needed in order for the component size and offset data match CI. 

## Test Pipelines
The E2E tests run in both PR and CI pipelines for RNW. The source for the pipelines can be found in [e2e-test.yml](https://github.com/microsoft/react-native-windows/blob/7dea848e43d2606087e5855c0ded29d4c76d93a0/.ado/jobs/e2e-test.yml). 

The pipelines run `yarn e2etest`. If the run fails, the pipeline will run `yarn e2etest:updateSnapshots` and publish the fresh snapshots as artifacts of the pipeline.

## Debugging E2E Tests in CI
### Increasing verbosity
By default the only messages printed during tests are related to errors returned by WinAppDriver or assertion failures. It is possible to increase verbosity to show individual WebDriver wire commands by editing [`/packages/e2e-test-app-fabric/jest.config.js`](../packages/e2e-test-app-fabric/jest.config.js).

```js
module.exports = {
...
  testEnvironmentOptions: {
    ...
    webdriverOptions: {
      // Level of logging verbosity: trace | debug | info | warn | error
      logLevel: 'error',
      ...
    },
  },
};
```

### Test Artifacts

If you have access to the AzureDevOps pipeline you'll be able to see test failures and debug crashes.
Here are the artifacts that are produced during the build:
- error screenshots of the app when a test failed
- test run XML - this contains some information like the name of the wdio test that failed and the JS stack
- tree dump outputs - you can compare these to the output of the main branch to see if there is a the difference responsible for the test failing. 
- crash dumps of the e2e test app (RNTesterApp)

You can access these by going to the AzureDevOps run for your PR and clicking on the artifacts link:

![image](https://github.com/microsoft/react-native-windows/assets/34109996/e24e8c7b-c269-49a7-86be-adeddfa2b001)

## Architecture

### WinAppDriver

WinAppDriver uses [UIA](https://docs.microsoft.com/en-us/windows/uwp/design/accessibility/accessibility-testing) to
inspect and manipulate a test application, allowing clients to connect to it using the w3c WebDriver protocol.

### WebDriverIO

WebDriverIO is a JavaScript library which connects to WinAppDriver using the WebDriver protocol. It provides [global
APIs](https://webdriver.io/docs/api) for querying the application UI tree such as selectors (see below) and a global `browser` object to manipulate the
test application.

### Jest

Jest is the test runner used for end-to-end testing, including assertsion libraries, test selection, etc. WebDriverIO setup is
provided by a custom environment [`@react-native-windows/automation`](../packages/@react-native-windows/automation).

### @react-native-windows/automation
This is a package that was created to handle the automated launch of an app during a test run. The package also exposes a series of API's that can be used by our Jest tests for interacting with the app and collecting data from it. The automation package takes a dependency on WebDriverIO and WinAppDriver. The package is called when the jest test runner begins running in the e2e-test-app-fabric directory. 

Some of the methods exposed by the automation package include findElementByTestId, setWindowPosition, waitUntil, setValue, getText, and dumpVisualTree. Methods like findElementTestId are implementing via WinAppDriver. Methods like setValue are implemented by WebDriverIO. dumpVisualTree is implemented within e2e-test-app-fabric's native code within RNTesterApp-Fabric.cpp. 

![image](https://github.com/user-attachments/assets/006c1030-3079-4434-94ca-d9a5950f8334)

### Tree Dump Tests
The algorithm for the tree dump tests can be found in RNTesterApp-Fabric.cpp inside the `DumpVisualTree` method. The tree dump tests dump both the visual and UIA tree for a particular control and its children. 

Here is the full list of visual tree information dumped during the tests:
> * Opacity
> * TestId
> * AccessibilityLabel
> * Uri (if Image component)
> * Size (if Image component)
> * Scale (if Image component)
> * Bundle (if Image component)
> * Type (if Image component)
> * Comment
> * Size
> * Offset
> * Visual Type
> * Brush Type
> * Color
> * Brush

For the full list of properties dumped from the UIA tree, see the Accessibility Wiki page. 

## Authoring Tests

Tests are written using Jest and WebDriverIO (see more below) against a test app running `RNTester`. `RNTester` example
pages are used as Test UI, which is examined via Jest tests. Tests should attempt to target an existing `RNTester` page, but "Legacy" tests exist as custom pages only used by e2e-test-app

### Writing a test against an RNTester example page

```ts
// LegacyControlStyleTestPage.test.ts

describe('FancyWidget', () => {

  beforeAll(async () => {
    await goToComponentExample('FancyWidget');
  });

  test('FancyWidget is populated with placeholder', async () => {
    // Query for an element with accessibilityId of "foo" (see "locators" below)
    const field = await app.findElementByTestID('foo');
    expect(await field.getText()).toBe('placeholder');
  });

});
```

### Adding a Custom RNTester Page or Sample

New examples may be integrated into the Windows fork of RNTester, [`@react-native-windows/tester`](../packages/@react-native-windows/tester). If you are looking to add a sample to a RNTester page that doesn't have a *.windows.js fork in the `@react-native-windows/tester` directory. You can create a newly forked page using [react-native-platform-override](https://github.com/microsoft/react-native-windows/tree/6fe7a666017c71ee8608c1548916ec851020c0e4/packages/react-native-platform-override). 

When adding a new sample, make sure the component you are looking to test has its `testID` property set. This property will be used by WinAppDriver to identify the component. To test that your new sample has its `testID` set correctly:
1. Launch the E2E test app and the Accessibility Insights app. 
1. Click on the "Live Inspect" tab and hover over your new sample. 
1. You should see the sample's `testID` as the component's `automationId` property.

⚠ View components are not accessible by default. If you are looking to add a test for a View component, it must have it's `accessible` property set to true. Verify the control can be accessed by WinAppDriver using the same steps as above. 

In many cases, it may be useful to upstream the new sample. Feel free to submit a PR to React Native to have your sample in react-native and reduce forking. 

If you are looking to author a new test page. Below is a code sample of how to add a page. Hooks are recommended to author the test page. (see [https://reactjs.org/docs/hooks-intro.html](https://reactjs.org/docs/hooks-intro.html) and this [Pluralsight course](https://www.pluralsight.com/courses/using-react-hooks) to learn more about Hooks)

```js
// ControlStyleTestPage.tsx
export const title = 'LegacyControlStyleTest';
export const description = 'Legacy e2e test for Control Styles';
export const examples = [
  {
    render: function(): JSX.Element {
      return <ControlStyleTestPage />;
    },
  },
];
```

```js
  // RNTesterList.windows.js
  ...
  {
    key: 'LegacyControlStyleTest',
    module: require('../examples-win/LegacyTests/ControlStyleTestPage'),
  },
  ...
```

Note after adding a new RNTester page or making an edit to an existing RNTester page you must rerun `yarn build` from the root of the repository and rebuild the e2e-test-app-fabric in order for your changes to be applied to the app and your next test run. 

## Writing Snapshot tests

E2ETests uses [snapshot tests](https://jestjs.io/docs/en/snapshot-testing) to detect unintended visual changes. Instead
of testing against the react tree, e2e-test-app-fabric compares the Windows Composition visual tree and the UIA tree. This allows testing the
correctness of ComponentViews.

The `dumpVisualTree` command dumps both the Windows Composition tree for the control and its UIA tree. See [E2E Testing Progress](https://github.com/microsoft/react-native-windows/issues/11422) for information on which properties are included within the tree dumps. Note: The tree dumps do not include the full tree of properties. 

```ts
import {dumpVisualTree} from '@react-native-windows/automation-commands';

test('Example test', async () => {
  const dump = await dumpVisualTree('test-id-here');
  expect(dump).toMatchSnapshot();
});
```

Snapshots can be updated by either:
1. Locally running `yarn e2etest:updateSnapshots`.
2. Copying from the "snapshots" artifact uploaded from a failing PR into the `test\__snapshots__` directory.

⚠ Note if you are seeing unexpected changes in the size/offset data within the snapshots, make sure your monitor's display scale to 100%. Windows machines often default to 150%. This is needed in order for the component size and offset data match CI. 

## Writing Functional Tests
To write functional tests we will make use of WebDriverIO/WinAppDriver API's. To see the full list of API's supported in the E2E test app see [AutomationElement APIs].

### Use setValue()/getText() for TextInput Testing
The WebDriverIO APIs of `setValue()` and `getText()` can be used to test out the functionality of TextInput components. Here is a sample: 

```ts
const component = await app.findElementByTestID('test-id');
await component.waitForDisplayed({timeout: 5000});
const dump = await dumpVisualTree('test-id');
expect(dump).toMatchSnapshot();
await app.waitUntil(
  async () => {
  await component.setValue('Hello World');
  return (await component.getText()) === 'Hello World';
},
{
  interval: 1500,
  timeout: 5000,
  timeoutMsg: `Unable to enter correct text.`,
},
);
expect(await component.getText()).toBe('Hello World');
```

Note WebDriverIO can sometimes input keyboard input too quickly leading to mistypes. For example, the TextInput in the above sample would read "Helol World" instead of "Hello World". To avoid test failures from this case, we have Jest retry the input until a timeout is reached. If the TextInput still does not display the correct text at the end of the timeout we can confidently say there is an issue with the TextInput control.

### Use click() and dumpVisualTree() for Visual State Change Testing on Components
The click() and dumpVisualTree() APIs can be used to test how a component visually changes following an onPress event. Here is a sample: 

```ts
 const searchBox = await app.findElementByTestID('example_search');
    await app.waitUntil(
      async () => {
        await searchBox.setValue("Cha");
        return (await searchBox.getText()) === "Cha";
      },
      {
        interval: 1500,
        timeout: 5000,
        timeoutMsg: `Unable to enter correct search text into test searchbox.`,
      },
    );
const component = await app.findElementByTestID('test-id');
await component.waitForDisplayed({timeout: 5000});
const dump = await dumpVisualTree('test-id');
expect(dump).toMatchSnapshot();
component.click();
const dump2 = await dumpVisualTree('test-id');
expect(dump2).toMatchSnapshot();
await app.waitUntil(
  async () => {
  await searchBox.setValue(['Backspace', 'Backspace', 'Backspace']);
    return (await searchBox.getText()) === "";
  },
  {
    interval: 1500,
    timeout: 5000,
    timeoutMsg: `Unable to enter correct search text into test searchbox.`,
  },
);
```
⚠ When using the click() API you must make sure that the component you are clicking on can be seen within the app window. If the component is currently offscreen (for example the component lives inside of a scrollview and is further down), WebDriverIO will try to click on the component at its offscreen location and end up un-focusing the app window. This causes a bunch of testing errors. Make sure to search for the example you are testing when the sample set is longer than the height of the app window. 

### Use moveTo() to test onHover Testing on Components
The moveTo() API can be used to test onHover events in React Native apps. Here is a sample: 
```ts
const component = await app.findElementByTestID(
      'pressable_feedback_events_button',
    );
    await component.waitForDisplayed({timeout: 20000});
    const dump = await dumpVisualTree('pressable_feedback_events_button');
    expect(dump).toMatchSnapshot();
    await component.moveTo();
    <check if onHover event occurred by dumping Visual Tree of element (if visual change onHover) or other>
```

The moveTo() API moves the mouse to the location of the caller component. This should trigger the onHover event for the component.