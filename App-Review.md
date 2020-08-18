This page is intended for Flathub reviewers.

All submitted applications are reviewed to meet the [[App Requirements]]. These reviews happen via comments on PR’s where we also have [labels](https://github.com/flathub/flathub/labels) to make note the status of a PR which is useful when no actions have happened over a long period.

Once a PR has been reviewed and is ready to be merged you should use the github action on the review repo with the /merge and /merge:beta commands. Any @names after the command will be invited as collaborators to the repository.

If you wish to do this manually you should:

1. Create a new repository matching the application-id under the
[flathub](https://github.com/flathub) organization
2. Push their latest commits to it (optionally rebase the commits)
3. In *Settings > Branches* mark `master` as protected to preserve history
4. Add the author of the PR in *Settings > Collaborators & Teams > Collaborators*
5. Close the PR linking to this new repository