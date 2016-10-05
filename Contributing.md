# Contributing on git
## Issues
- Never write code that is not tracked by an issue. 
- Anyone can create an issue. Make sure the issue is descriptive if the title is not self-explanatory. 
- If you are working on the issue you create assign it to yourself. The assignment box on the github GUI is on the right side of the screen. Here's [an example](https://github.com/JakeNarkizian/sound-send/issues/2).
- Only one person should be assigned an issue at a time. 

##  Branches
- **Never commit code directly to the master branch** this is how bugs are introduced, and how code is lost.  
- Instead create a new branch specifically for the resolution of the issue you are working on.
- The name scheme should be as follows ```issues/<issue number>-<brief description>``` for example ```issues/1-add-release-plan```. If your branch addresses multiple issues include every issue separated by a dash. For example ```issues/1-2-add-planning-docs```.
 - The issues prefix creates a virtual subdirectory on github, it does not strictly have to be ```issues``` but use something meaningful e.g. ```features```
 - The issue number is very important. It lets github track which branch addressed which commit. This will be very useful when debugging. 

## Commits
- Each commit on your branch should address a single issue. A branch can address multiple issues but generally it is a bad idea to address multiple complex issues. These should be split into separate branches. This way you will reduce the likelihood of merge conflicts. 
- Commit messages [should be meaningful](http://chris.beams.io/posts/git-commit/). The first line is the most important and should summarize when your commit actually does. **It should also include the issue the commit is addressing** in the following format (note this format is strict as GitHub requires them to link issues with commits) ```<commit title> (resolves #<issue number>)```. For example ```Adds release plan document (resolves #1)```. This is important because it allows GitHub to link the commit to the issue. The issue is then auto resolved once the commit is merged. Also if we need to look through how an issue was resolved in the future adding this string will save a lot of time.
- The first line should be followed by an empty line if you have more to say. For example 
```
Adds feature x (resolves #17)

This feature will help y do z.
```
- When your code is ready for merging [squash your commits](https://ariejan.net/2011/07/05/git-squash-your-latests-commits-into-one/) into a single commit per each issue that your branch addresses. 
For example:
```
Adds release plan document (resolves #1)
Adds sprint plan document (resolves #2)
```