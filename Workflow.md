For this project we need some kind of simple way to keep track of our work that does not take too much time from us.
For this reason we use githubs built in `issues` as "a todo list".

We use The online tool https://waffle.io to manage theese issues in an convenient way. This should keep us organized enough :+1: 

# Here's how it works
## Chapters
This game is heavily story based and for that reason it is divided into different "chapters". Each of theese chapters is a major release and should build on top of the previous chapter in the game. 

## Github issues
Issues are created on github to break down chapters into concrete tasks for us developers to work with. Theese issues are created by the lead developers that are in charge of the Game's story line. But if a developer wants to implement a cool feature in the game, it is totally ok to create a issue and to start developing it.

## Pull requests
To minimize bugs and to spread knowledge across the dev team we use pull requests to merge our individual work with the `dev` branch (or `graphics` branch for designers). This is done by creating a `pull request` from our issue branch to the dev/graphics branch. After the pull request has been created then another team member needs to accept that pullrequest. When the pull request has been accepted your work will be added to the dev/graphics branch.

## What you should do as a developer
1. Log into https://waffle.io and pick an issue to work with from the "Ready for development" category. Drag it to the "In progress" category and fill in the necessary info.
2. Check out a new branch in git after the following convention: `issues/[ISSUE NUMBER]`. if I started working on an issue with the number 64, i would name the new branch `issues/64`. If you want to work with the Unity project then your new branch should be based on the `dev` branch. If you want to design/draw graphics then your issue branch should be based on the `graphics` branch. Need help with branching? [Check this page](https://github.com/TheSaltySalmon/freeloader/wiki/Committing-your-work)
3. Work on the issue. Commit your work to your issue branch.
4. When you feel that your issue is done, create a new Pull Request on https://github.com/TheSaltySalmon/freeloader/compare from your issue branch to the dev branch (or the graphics branch if you are a designer).
5. Someone else in the project needs to review your pull request in order for it to merge with the base branch. So you need to wait for that to happen.
6. After the pull request has been reviewed and completed, drag your now completed issue in https://waffle.io from "In Progress" category to "Done".

