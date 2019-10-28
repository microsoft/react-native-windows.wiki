# Disable Unstable Integration Test case
This is from [PR 3542](https://github.com/microsoft/react-native-windows/pull/3542)
If there is a test that runs fine locally but for some obscure reason fails in the CI loop, it's better to disable it in the test filter criteria:
```
Desktop.IntegrationTests.Filter: (FullyQualifiedName!~WebSocketJSExecutorIntegrationTest)
```