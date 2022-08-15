To create a Hotfix release use the following steps.

1. Create a "hotfix" branch off of the release tag of the release requiring the hotfix. If there's an existing hotfix branch it should be deleted. Replace TAG_NAME with the name of the release tag e.g. CoEStarterKit-August2022
   ```
   git checkout tags/TAG_NAME -b hotfix
   ```
1. Create a new branch based on the hotfix branch. Replace MY_HOTFIX_BRANCH_NAME with the name of the branch you will make your changes in.
   ```
   git checkout hotfix -b MY_HOTFIX_BRANCH_NAME
   ```
1. Make your changes in MY_HOTFIX_BRANCH_NAME
1. Commit the changes and create a PR from MY_HOTFIX_BRANCH_NAME to Hotfix
