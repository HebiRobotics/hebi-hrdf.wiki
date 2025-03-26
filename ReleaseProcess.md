Preparation:

1. Determine new version using semantic versioning, looking at the changes from /main to /develop.
1. Ensure the version number has been changed in the latest develop branch (listed as current in FORMAT.md and included in the versions enum therein).
1. Check that the CHANGELOG.md file has been updated

Release:

1. Open PR to merge `develop` -> `main`, titled "Version <version> Release"
1. After merge, go to the GitHub [Releases](https://github.com/HebiRobotics/hebi-hrdf/releases) page, and click "Draft New Release"
1. Choose to create a new tag on main for the release, and match style with previous releases for the tag and title.  Add the changelog into the release description.
1. Update corresponding APIs and HRDF parsers/converters
- MATLAB
- Scope
- C/C++/Python
- ROS