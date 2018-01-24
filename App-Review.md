This page is intended for Flathub reviewers.

All submitted applications are reviewed to meet the [[App Requirements]]. These reviews happen via comments on PR’s where we also have [labels](https://github.com/flathub/flathub/labels) to make note the status of a PR which is useful when no actions have happened over a long period.

Once a PR has been reviewed the steps for reviewers to take after:

1. Create a new repository matching the application-id under the
[flathub](https://github.com/flathub) organization
2. Push their latest commits to it (optionally rebase the commits)
3. In *Settings > Branches* mark `master` as protected to preserve history
4. Add the author of the PR in *Settings > Collaborators & Teams > Collaborators*
5. Close the PR linking to this new repository

A script to aid in steps 1, 2, and 5 can be found here: https://gist.github.com/TingPing/62714aea793856e42c7c556dc46caf49

Note this script does require installing `gh` via `npm` and does require some configuration.