The goal of these guidelines is to ensure that the applications hosted on Flathub are safe to use and integrate well in the desktop experience.

# License

All content hosted on Flathub **must** allow for redistribution and the license **must** be correct in the appdata file.

# Repository layout

Each application recipe is hosted in its own repository, together with supporting data such as patches an scripts that are referenced from the manifest. The repository must be named after the application ID, and the recipe should be at the top level, and also be named after the application ID, with the extension .json.

For example, for gnome-recipes (whose application ID is org.gnome.Recipes), the repository is org.gnome.Recipes, and
the recipe is called org.gnome.Recipes.json.

# Application IDs

The application ID needs to be unique to the developer of the application and the convention for this is to
be based on the reverse-DNS of the project, e.g. `org.project.Application`. Application IDs however do not
support all the same characters as DNS such as `-` or elements starting with a digit. The convention for
these is to replace `-` with `_` and prefix leading digits with `_` e.g. `org.7-zip` would turn into `org._7_zip`.

# Stable releases, reproducible builds

At this point, Flathub is only hosting stable application releases not development snapshots. Therefore, the manifest **should** refer to tarballs or git tags and **must** not be the tip of a branch.

In case you build from a git tag, please specify both the tag name and the commit id, like so:
```
   "branch": "1.0.4",
   "commit": "cdfb19b90587bc0c44404fae30c139f9ec1cca5c"
```
This makes the build reproducible, since a tag can otherwise change its value over time. You can also use only a commit, but specifying a tag name if there is one is good for readability.

# Branches and runtimes

Flathub always builds in the flatpak branchname "stable", and it always passes --default-branch=stable, so you don't need to specify a branch key. But if you do (not recommended), it must be "stable".

Flathub requires that you build against an sdk that is itself hosted on Flathub. The same goes for sdk extensions that may be required to build your application. The easiest way to see what runtimes are currently available is to install the flathub remote and use
```
flatpak remote-ls --runtime flathub
```

# Desktop integration

Currently flathub is focused on graphical desktop applications and not CLI/TUI applications.

All applications in flathub **must** ship with appstream data, a desktop file, and an application icon.

The appstream file **must** pass `appstream-util validate-relax` and **should** pass `appstream-util validate-strict`.

The appstream file **should** include releases with versions and ideally changelogs.

The desktop file **must** pass `desktop-file-validate`.

Installed icons **should** be scalable SVGs or provide high resolution PNGs.

# Review process

All reviews happen via comments on PR's. We also have [labels](https://github.com/flathub/flathub/labels) to make note the status of a PR which is useful when no actions have happened over a long period.

## Post-review

Once a PR has been reviewed the steps to take after:

1. Create the new repository under the [flathub](https://github.com/flathub) organization
2. Push their latest commits to it (optionally rebase the commits)
3. In *Settings > Branches* mark `master` as protected to preserve history
4. Add the author of the PR in *Settings > Collaborators & Teams > Collaborators*
5. Close the PR linking to this new repository

A script to aid in steps 1, 2, and 5 can be found here: https://gist.github.com/TingPing/62714aea793856e42c7c556dc46caf49

This script does require installing `gh` via `npm` and does require some configuration.

## Once merged

Here are some documentation on how to maitain your application once it is accepted into flathub: [[Maintaining-an-application-on-flathub]]