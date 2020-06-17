## Creating a Preview Release

### 1. Choose the build to promote

Find a commit corresponding to a published nightly build. These commits have a message starting with "applying package updates", such as this one:

> ⚠ *Once react-native-windows catches up to Facebok master, this build chosen must use the matching version of react-native Facebook selected as the base of their stable branch.*

![image](https://user-images.githubusercontent.com/835219/84863680-2ab76b00-b02a-11ea-834a-80d72828be4d.png)

Check out this build locally. E.g. `git checkout c9f39b4`

### 2. Create a stable branch with new configuration
Run `node packages/scripts/promoteRelease.js --release preview --rnVersion 0.xx`

This script will locally create a stable branch and update various configuration files and manifests in the repo to work correctly with the stable branch. After running the tool, a new `0.xx-stable` branch should be locally checked out with changes committed.

### 3. Update the stable branch to a public `react-native` build
At this point the branch is still depending on a nightly build of react-native. Dependencies should be upgraded to the Facebook RC build closest to nightly build (e.g. 0.63.0-rc.0). This update may or may not introduce new changes. A quick way to check is to compare branches on the facebook/react-native Github repo and look for any commits before the first RC version. E.g. for 0.63, there were 5 commits cherry-picked into 0.63-stable before the first RC.

![image](https://user-images.githubusercontent.com/835219/84867127-8df7cc00-b02f-11ea-8956-fafa4e54a6de.png)

After updating, do a `yarn install` to regenerate the lockfile and commit the resulting change.

### 4. Perform manual validation
Manual validation should be performed before publishing the build to ensure there aren't any showstopper issues. The validation performed is outside the scope of this document.

### 5. Push the build
Once ready, push your local branch directly to the `microsoft/react-native` repo. E.g. `git push origin 0.63-stable`. This will immediately kick off a job to publish the new build.
> ⚠ *Your build will not go through CI validation before publishing. Be sure to perform any needed validation locally (e.g. if going from nightly to RC added any changes)*

## Promoting a Preview to Latest

### 1. Move the current latest release to legacy
To prevent older branches from being published as `latest` we need to change the tag they publish as. To do that:
1. Check out the current branch for `latest` (the one before preview)
2. run `node packages/scripts/promoteRelease.js --release legacy --rnVersion 0.xx`
3. Create a PR with the generated commits to the `latest` branch

### 2. Check out the preview branch
Ensure there are no pending changes to be published (changefiles in the changes directory).
> ⚠ *Any changefiles targeting preview that slip through after promotion will have the wrong change type and prevent publishing changes*

### 3. Perform manual validation
Same as above, we want to do a final check to see if there are any issues that may have slipped in.

### 4. Update configurations to release as `latest`
1. Run `node packages/scripts/promoteRelease.js --release latest --rnVersion 0.xx`
2. Create a PR with the results
