## Release Checklist
This checklist contains the set of tasks that should be completed before every release. An issue should be created prior to the start of the work on the next release with the contents below. The issue should then be pinned in the repo for easy discoverability. Each task should have an assignee. This should be indicated by adding the GitHub username of the assigned dev next to the task like this: (<username>). 
**Before Preview**
- [ ] Draft GitHub release notes from commit log 
- [ ] Promote canary build to preview using [wiki instructions](https://github.com/microsoft/react-native-windows/wiki/How-to-promote-a-release)
- [ ] Push build to stable branch
  - [ ] Enable CI schedule for new branch of [CI pipeline](https://dev.azure.com/ms/react-native-windows/_apps/hub/ms.vss-ciworkflow.build-ci-hub?_a=edit-build-definition&id=468&view=Tab_Triggers)
  - [ ] Update [dashboard @ms](https://dev.azure.com/ms/react-native-windows/_dashboards/dashboard/28deb05d-f5bb-43e6-8aa9-36ad5e5476fb) with an entry for `CI ${version}`
  - [ ] Add release schedule for the new stable branch of [publish pipline](https://dev.azure.com/microsoft/ReactNative/_apps/hub/ms.vss-ciworkflow.build-ci-hub?_a=edit-build-definition&id=63081&view=Tab_Triggers)
  - [ ] Update [dashboard @microsoft](https://dev.azure.com/microsoft/ReactNative/_dashboards/dashboard/8ea77a11-83e2-493a-873f-9cd4562f213d) with an entry for `Publish ${version}`
- [ ] Update GitHub release notes to use manually curated notes instead of a changelog
- [ ] Post release notes internally
-----
**After Preview**
- [ ] Move most issues targeting current release
- [ ] Test updated gallery app using [wiki instructions](https://github.com/microsoft/react-native-gallery/wiki/Manual-Validation-Steps-for-RNW-Release)
- [ ] Check [CI Runs](https://github.com/microsoft/react-native-windows-samples/actions?query=workflow:*(Upgrade)) for Upgrading Sample Apps (@jonthysell )
- [ ] Snap Hermes-Windows release
- [ ] Do a pass on API Docs using [wiki instructions](https://github.com/microsoft/react-native-windows/wiki/API-documentation#validating-api-docs-for-a-release)
- [ ] Integrate any applicable patch/prerelease releases for React Native
-----
**Before Release**
- [ ] Ensure doc issues are addressed
- [ ] Promote `latest` build to `legacy` using [wiki instructions](https://github.com/microsoft/react-native-windows/wiki/How-to-promote-a-release) 
-----
**Release**
- [ ] Update preview release notes with any changes from cherry-picked PRs
- [ ] Update samples
- [ ] Update React Native Gallery
- [ ] Publish React Native Gallery
- [ ] Promote `preview` build to `latest` using [wiki instructions](https://github.com/microsoft/react-native-windows/wiki/How-to-promote-a-release) 
- [ ] Update GitHub release notes to use manually curated notes instead of a changelog
- [ ] [Update website](https://github.com/microsoft/react-native-windows-samples/tree/main/website#cutting-documentation-for-a-new-react-native-windows-release)
- [ ] Send out internal release announcement
- [ ] Update CI to use /apiVersion 0.XX -- After Website Updated
- [ ] Ensure Accessibility is tested through updated Gallery