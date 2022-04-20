# Summary

The purpose of Component Governance (CG) is to scan our repo and identify when we're using components (dependencies) that have known security issues. In order to be "in compliance" with CG, we need to upgrade our dependencies to versions without known security issues. In particular, we do not want to publish Microsoft-signed binaries that contain known security issues at the time of publishing.

# How it Works

## The CG Detection Task

There is a Component Governance Detection ADO task. By default ADO automatically injects the task into all pipelines on both the MS and Microsoft ADO instances.

However, the task must run after the product has built to be in compliance. So in our case, we disable this auto-injected task, and add the task manually after all of our build tasks.

When the task runs, it crawls all of the inputs and outputs of the build to generate the list of dependencies. It does this by looking for key files which specify dependencies, such as package.json for NPM packages, and packages.config and csproj files for NuGet packages.

After scanning, this component package/version information is registered with the CG servers, which then populate ADO with the results of the scans as "alerts". By default, the detection task will still pass even if security issues are found. However we can (and sometimes do) override this behavior and cause the task to fail so that the pipeline fails when a security issue is detected. Our Publish pipeline does this on stable branches to ensure that we don't publish NuGet packages with known vulnerabilities.

## Tracking CG Compliance in ADO

We can then check the Compliance section of ADO for a list of the various Component Governance alerts. For example:

| Alert          | Affected component    | Type | Pipelines                           | Severity |
|----------------|-----------------------|------|-------------------------------------|----------|
| [CVE-2021-23369](https://nvd.nist.gov/vuln/detail/CVE-2021-23369) | handlebars (4.7.6)     | Npm  | Publish (Build Desktop) and 1 other | 🔴 High  |
| [CVE-2020-7789](https://nvd.nist.gov/vuln/detail/CVE-2020-7789)  | node-notifier (8.0.0) | Npm  | Publish (Build Desktop) and 1 other | 🟠 Medium |

The alert name is often a unique identifier from the [NIST's National Vulnerability Database](https://nvd.nist.gov/vuln) which tracks software vulnerabilities. Then you get the name of the affected component, its type, which ADO pipeline(s) that identified the component, and finally the severity of the component.

Clicking on the vulnerability (or searching for the identifier in NIST's database online) will give the status of the vulnerability, including potential mitigations, such as which version of the software contains a fix. With OSS projects, this may even include links to the actual PR that resolved the issue.

### Tracked vs. Untracked Branches

The CG system as concept called "tracked" branches. Essentially, compliance within Microsoft is only really measured against pipelines run against tracked repo branches. The default branch (master or main) is always tracked, but other branches can be set to be tracked too.

Besides master, we should always track branches for which we are shipping signed binaries. (Further information about the use of tracked branches comes up below under [Known Issues](#known-issues)).

## Clearing Alerts for RNW

Typically, clearing an alert in RNW means upgrading the dependency to a newer version where the vulnerability has been fixed. Then, when re-running the pipeline which found the issue, the presence of the newer version will clear the alert in ADO. (Sometimes this doesn't work as expected, see [known issues](#known-issues) below).

**Important:** Despite surfacing a "Dismiss" button in the CG UI next to each alert, we are not allowed to just use it. It's there for when special explicit exemptions to policy must be made, and requires various justifications, reviews, and appropriate legal sign-off documentation to complete.

> For general information on updating dependencies to resolve CG alerts, see [Updating dependencies | Docs - Microsoft Open Source](https://docs.opensource.microsoft.com/tools/cg/how-to/updating-dependencies/) (MSFT Internal)

### Clearing Alerts for NPM Components

Clearing an alert for a NPM-based component typically means making sure we (both directly and indirectly) only use versions where the issue has been resolved. However, due to the large dependency graph of the RNW mono-repo, it can be sometimes hard to determine where and why a particular package is being referenced.

Resolving the alert will require some investigation work and a good understanding of [Semantic Versioning (SemVer)](https://semver.org/).

The first step is to use the `yarn why` command in the repo. In the case of the "handlebars" package above, you would call `yarn why handlebars`. Yarn will then list out the versions of the package being used and which branches of the dependency tree ultimately lead to it being included.

Now, the absolute easiest situation to resolve is when the offending package was fixed in a version that still meets the semantic versioning requirements of the packages that depend on it. Continuing the example above, the bug was in `handlebars@4.7.6` and resolved in `handlebars@4.7.7`. Let's say you look at the result of the `yarn why handlebars` command, and in checking the packages that depend on `handlebars`, you find that they specify something like `handlebars@^4.7.0` in their `package.json` files. This means they would accept `handlebars@4.7.6` or `handlebars@4.7.7`.

In this case, we're probably only using `handlebars@4.7.6` because that's what's in our `yarn.lock` file. The solution is to remove the `handlebars` entry from the `yarn.lock` file and re-run `yarn install`. The resulting diff to `yarn.lock` would look something like:

```diff
handlebars@^4.7.0:
-  version "4.7.6"
-  resolved "https://registry.yarnpkg.com/handlebars/-/handlebars-4.7.6.tgz#d4c05c1baf90e9945f77aa68a7a219aa4a7df74e"
-  integrity sha512-1f2BACcBfiwAfStCKZNrUCgqNZkGsAT7UM3kkYtXuLo0KnaVfjKOyf7PRzB6++aK9STyT1Pd2ZCPe3EGOXleXA==
+  version "4.7.7"
+  resolved "https://registry.yarnpkg.com/handlebars/-/handlebars-4.7.7.tgz#9ce33416aad02dbd6c8fafa8240d5d98004945a1"
+  integrity sha512-aAcXm5OAfE/8IXkcZvCepKU3VzW1/39Fb5ZuqMtgI/hT8X2YgoMvBY5dLhq/cpOvw7Lk1nK/UF71aLG/ZnVYRA==
   dependencies:
     minimist "^1.2.5"
     neo-async "^2.6.0"
```

This change should be sufficient to clear the alert, without having to modify any other files, so go ahead and submit the PR.

However it's not always that easy. Sometimes packages depending on the offending package won't accept the fixed version, because it's out of range according to their `package.json` file.

If it's a package we own, from our repo, (say `react-native-windows` depends directly on the offending package) then the fix is probably as easy as updating its `package.json` file to accept the newer dependency and then re-running `yarn install`.

However, if it's not a package we own, then you'll need to work your way up the dependency chain and check each dependency along the way to see if and where (in what version) the owners have taken fixes to require the newer, fixed versions of the vulnerable dependency. This usually means investigating the source and/or release notes of each package in the chain.

For example, let's say we have the dependency chain RNW#A#B#C, where C is the package with a vulnerability. C has been updated, so we need to check which version of B consumes that update. Then we check which version of A consumes the updated B. Finally we make sure that RNW consumes that updated version of A.

Of course, sometimes you'll find a break somewhere in the dependency chain, where one or more packages we don't control haven't updated their dependencies. Given the example above, let's say package A is still using an old version of B and there's no new version of A to update to. In that case, while we wait for A to update, our final trick is to add a [Yarn Resolution](https://classic.yarnpkg.com/lang/en/docs/selective-version-resolutions/) to our repo's root `package.json` file.

Adding a resolution will force yarn to only install the one updated version of a package, regardless of which versions are asked for in the dependency chain. Note that this may cause build breaks or runtime errors if the package's APIs have changed too much between versions. Therefore, yarn resolutions are often only a short-term solution, until the intermediate packages in the dependency chain can be updated properly.

**Final note:** The final resolution for any given CG alert may require a combination of the above strategies to get everyone on a non-vulnerable version of a package. Furthermore, sometimes it's not possible to update to a newer version of a package without having to update the consuming code to reflect API changes. If the consuming code is not owned by us, you may need to file issues and/or PRs on the repos of such packages and wait until a new release that you can upgrade to. In the worst-case scenario, where getting a dependency to release an update is not possible, resolving the CG alert may require patching/removing/replacing the dependency altogether.

### Clearing Alerts for NuGet Components

Clearing an alert for a NuGet based component typically means bumping the version number for the affected package in the appropriate `packages.config` or project files. Remember that for C++ projects using `packages.config`, you must update both the version number in `packages.config` and the hardcoded references to that version specified within the `.vcxproj` file.

### Clearing Other Alerts

CG also raises non-security alerts, such as when a component has legal issues (like having an unclear OSS license). Clicking on the alert will give information on how to resolve it.

# RNW Component Governance Links

* [Component Governance Docs](https://docs.opensource.microsoft.com/tools/cg/) (MSFT Internal Only)
* [Component Governance - Compliance for ms/react-native-windows](https://dev.azure.com/ms/react-native-windows/_componentGovernance/) (For alerts found during the CI and PR pipelines) (MSFT Internal Only)
* [Component Governance - Compliance for microsoft/ReactNative](https://dev.azure.com/microsoft/ReactNative/_componentGovernance/) (For alerts found during the Publish pipeline) (MSFT Internal Only)

# Known Issues

## Alerts remain in ADO even after addressing them in the repo

One annoying quirk of the CG system is that alerts are registered to the exact repo branch and versions of the ADO pipeline that reported them. Furthermore, CG keeps track of the exact job step within the pipeline that called the detection task. So the only way to automatically clear an alert is to apply the fix and re-run the _exact same_ job step in the same pipeline in the same branch.

However, as pipelines change over time, sometimes you'll apply a fix, re-run what you think is the same pipeline, and the CG alert won't go away. The alert is probably still be tied to an older job step that no longer runs. Unfortunately, the CG alert system provides practically zero guidance on how to proceed.

The quickest check you can do is make sure that only results from the most recent pipeline runs are considered. To do this:

1. Go the Component Governance page in ADO
2. Click on the gear for "Governed repository settings"
3. Select the "Tracked branches and pipelines" tab
4. Click on the wrench next to the branch with the alert

There you should see a list of pipeline job steps and dates. Make sure only the entries with the latest date are checked, then click Submit. Now go back and see if the out-of-date CG alert has been removed.

### Details on how old CG alerts linger

Practically speaking, in RNW, we run CG at the end of every build of every architecture/configuration combination in a pipeline. So let's say you run the "CI" pipeline once against master, and there's a single security issue. CG will show one alert, registered against dozens of "pipelines" ("CI Desktop x86", "CI Universal x64", etc.) because each flavor ran as a different job step.

The only way to clear the alert is to have a clean run against every "pipeline". However, as mentioned before, the CG system isn't very helpful in this regard - all you've given is the static "name" of the pipeline job step, i.e. "CI Desktop x86" with the date it was last ran. So, if the ADO pipeline has changed in any way, but the job step name hasn't, you may find what appear to be duplicate entries within the "pipelines" list for an alert.

So a most common scenario is:
1. Pipeline v1 ran on Day 1 and found a vulnerability
2. Pipeline v1 was later updated for unrelated reasons to Pipeline v2
3. Pipeline v2 runs on Day 2, so now the alert has two sets of pipelines registered to it:
    1. Pipeline v1 on Day 1
    2. Pipeline v2 on Day 2
4. Someone sees the alert later and fixes it
5. Pipeline v2 runs on Day 3, and it clears all registrations from Pipeline v2, but not the registrations from Pipeline v1
	
CG will never let go of the Pipeline v1 registrations, so the alert stays active. The CG system literally only records the name of the job step and the date it ran (and not, say, the commit that ran), and since the branch has already moved forward, it's basically impossible to the branch back into the state where it both has the fix and the pipeline CG will recognize a re-run of Pipeline v1.

This is _By Design_ expected behavior of CG alerts. Repo owners are responsible for telling CG to no longer track results from the technically no longer existing Pipeline v1. This can only be done on "tracked" branches by:

1. Go the Component Governance page in ADO
2. Click on the gear for "Governed repository settings"
3. Select the "Tracked branches and pipelines" tab
4. Click on the wrench next to the branch with the alert
5. Uncheck the offending Pipeline v1s
6. Click Submit

The alert should go away.

Now unfortunately, the actual string shown is the name of the job step, which probably hasn't changed between pipeline versions, and certainly doesn't have any useful versioning information in it. So it's almost never as easy as "just uncheck the Pipeline v1s".

In RNW's case you'll see the aforementioned dozens of "CI Desktop x86", "CI Universal x64" entries, with multiple duplicates of each. Your only option is to pay attention to the "Last Scan Date", and uncheck all of the older duplicates.

Over time (after 60 days?) CG will clear out the old, untracked registrations so they stop cluttering up the UI.

## False Detections from Test Assets

As mentioned above, the CG detection task works by looking for certain key files like `package.json`. However, it doesn't actually check whether the files (or the purported dependencies) are used in our project. So if you had a `package.json` file as a test asset (say as an "expected value" to check against the output of a new project unit test), CG will check the dependencies within for security issues, even though the file isn't ever actually used to download those dependencies.

When this happens, the best fixes are to either remove the test asset (if possible) or embed the information in the test in such a way that it's not written to disk where the CG detection task will find it.

## CG always errors during PR pipelines

At the end of the CG detection task, it tries to contact CG servers to report the results. However, only certain pipelines have the right permissions to contact the CG servers. PR pipelines running against repos hosted in GitHub do not have sufficient permissions to submit results, so you'll get the following error:

`Microsoft.VisualStudio.Services.Governance.ComponentDetection.HandledServiceException: An error occurred due to bad configuration or some other consumer issue, Component Governance is responding as expected. `
`---> Microsoft.TeamFoundation.Core.WebApi.ProjectDoesNotExistException: VS800075: The project with id 'vstfs:///Classification/TeamProject/8d8e50dd-c5b4-4b44-8668-86558c5aa5b7' does not exist, or you do not have permission to access it. `
	
This is _By Design_ and is to make sure PRs (which run under the context of the user who submitted the PR) don't interfere with CG by adding or removing CG alerts. It is expected that you don't run CG as a part of any PR pipelines, and instead rely on other pipeline runs to catch issues after the code as been merged.