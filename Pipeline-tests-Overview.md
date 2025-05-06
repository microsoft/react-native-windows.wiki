**React Native Windows Test Suite**

*   **Static Analysis & Tooling**
    *   **Linting**
        *   Job: [`linting.yml`](.ado/jobs/linting.yml)
        *   Code: [`vnext/.eslintrc.js`](vnext/.eslintrc.js), [`@rnw-scripts/`](packages/@rnw-scripts/)
    *   **Node Tests**
        *   Job: [`node-tests.yml`](.ado/jobs/node-tests.yml)
        *   Code: [`@rnw-scripts/`](packages/@rnw-scripts/), other `packages/` utils
    *   **CLI Tests**
        *   Job: [`cli-init-windows.yml`](.ado/jobs/cli-init-windows.yml)
        *   Code: CLI execution scripts (validating `react-native windows init`)
    *   **Component Governance**
        *   Template: [`component-governance.yml`](.ado/templates/component-governance.yml)
        *   Code: External scanning tools

*   **Code Unit Tests**
    *   Jobs: [`desktop.yml`](.ado/jobs/desktop.yml), [`integration-test.yml`](.ado/jobs/integration-test.yml)
    *   **C++ Unit Tests**
        *   RNW: [`vnext/Microsoft.ReactNative.Cxx.UnitTests/`](vnext/Microsoft.ReactNative.Cxx.UnitTests/) (e.g., [`TurboModuleTest.cpp`](vnext/Microsoft.ReactNative.Cxx.UnitTests/TurboModuleTest.cpp))
        *   MSO: [`vnext/Mso.UnitTests/`](vnext/Mso.UnitTests/) (e.g., [`functorTest.cpp`](vnext/Mso.UnitTests/functional/functorTest.cpp), [`activeObjectTest.cpp`](vnext/Mso.UnitTests/activeObject/activeObjectTest.cpp))
        *   JSI: [`vnext/ReactCommon/TEMP_UntilReactCommonUpdate/jsi/jsi/test/testlib.cpp`](vnext/ReactCommon/TEMP_UntilReactCommonUpdate/jsi/jsi/test/testlib.cpp)
    *   **C# Unit Tests**
        *   CodeGen: [`vnext/Microsoft.ReactNative.Managed.CodeGen.UnitTests/`](vnext/Microsoft.ReactNative.Managed.CodeGen.UnitTests/) (e.g., [`OptionsTests.cs`](vnext/Microsoft.ReactNative.Managed.CodeGen.UnitTests/OptionsTests.cs), [`CodeGenEnumSerializerTests.cs`](vnext/Microsoft.ReactNative.Managed.CodeGen.UnitTests/CodeGen/CodeGenEnumSerializerTests.cs))

*   **Integration Tests**
    *   Jobs: [`integration-test.yml`](.ado/jobs/integration-test.yml), [`desktop.yml`](.ado/jobs/desktop.yml)
    *   **C++ Integration**
        *   RNW: [`vnext/Microsoft.ReactNative.IntegrationTests/`](vnext/Microsoft.ReactNative.IntegrationTests/) (e.g., [`TurboModuleTests.cpp`](vnext/Microsoft.ReactNative.IntegrationTests/TurboModuleTests.cpp))
        *   Desktop: [`vnext/Desktop.IntegrationTests/`](vnext/Desktop.IntegrationTests/) (e.g., [`RNTesterIntegrationTests.cpp`](vnext/Desktop.IntegrationTests/RNTesterIntegrationTests.cpp))
    *   **C# Integration**
        *   RNW: [`vnext/Microsoft.ReactNative.Managed.IntegrationTests/`](vnext/Microsoft.ReactNative.Managed.IntegrationTests/) (e.g., [`TurboModuleTests.cs`](vnext/Microsoft.ReactNative.Managed.IntegrationTests/TurboModuleTests.cs))
    *   **JS Helpers**
        *   RNW: [`vnext/Microsoft.ReactNative.IntegrationTests/JsiTurboModuleTests.js`](vnext/Microsoft.ReactNative.IntegrationTests/JsiTurboModuleTests.js)

*   **End-to-End Tests**
    *   Job: [`e2e-test.yml`](.ado/jobs/e2e-test.yml)
    *   **Test App & Runner:** [`packages/e2e-test-app/`](packages/e2e-test-app/)
    *   **Test Suites:** [`packages/e2e-test-app/test/`](packages/e2e-test-app/test/) (e.g., [`MouseClickTest.test.ts`](packages/e2e-test-app/test/MouseClickTest.test.ts))
    *   **Target Examples:** [`packages/@react-native-windows/tester/`](packages/@react-native-windows/tester/) (e.g., [`TextInputExample.windows.js`](packages/@react-native-windows/tester/src/js/examples/TextInput/TextInputExample.windows.js))

*   **Platform Specific**
    *   **macOS Tests**
        *   Job: [`macos-tests.yml`](.ado/jobs/macos-tests.yml)
        *   Code: macOS specific scripts/tooling tests defined in the job.