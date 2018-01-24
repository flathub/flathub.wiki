This is a guide in how to maintain your application once it is on flathub. It assumes your application is already on flathub, and that you have access rights to its repository. If this is not true, please read the [[Submission-Guidelines]] and [[Review-Guidelines]] first.

## The repository

The build information for each application on flathub is stored in a repository on github in the flathub organization. For example, the blender one is here: https://github.com/flathub/org.blender.Blender. On the `master` branch of this repository is stored the primary build version of the app. You are free to use the other branches however you see fit.

## Buildbot

There is a buildbot instance running on https://flathub.org/builds, which monitors the github repositories. Each time that `master` branch changes it queues a build of the application, and if the build succeeds on all the architectures, then it is automatically signed and imported into the flathub flatpak repo and will be available to your users.

You can track your build status and follow the build logs for current and historic builds on the buildbot instance website.

## Test builds and pull requests

Buildbot also monitors the comments on any pull requests in your repostory, and if the include the magic word `bot, build` (by a repo collaborator or owner) then it will start a test build. Test builds are similar to regular build, except the results are thrown away instead of being reported into the flathub repo.

This is a great way to do updates, you do an update locally and tests that it works. Then you can make a pull request against master to verify that it builds on all architectures before you merge it.

## Limiting the set of architectures to build on.

Flathub has builders for i386, x86-64, arm and aarch64, and by default all applications build on all these. However, for various reasons your application may not work on a specific architecture. You can then create a file called `flathub.json` in your repository which can control this. For example, here are two samples:
   
Don’t build on arm:

    {
      "skip-arches": ["arm"]
    }

Only build on x86-64:

    {
      "only-arches": ["x86_64"]
    }

## Getting Help

If anything is not working or there is some behaviour you don’t understand, come to the #flatpak channel on freenode where most of the time there are flathub admins available that can help you.