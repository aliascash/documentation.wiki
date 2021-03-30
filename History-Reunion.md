# Alias development history reunion

The project was started back in 2016. The initial commit was aa80c202, which was unfortunately performed exactly as that: An initial commit on an empty respository instead of a modifying commit on a forked repository. So we have had no real connection to our ancestor projects, from which the projects was forked content wise.

To fix this we will perform some changes on the project structure, which will be explained on the next chapters.

## Reunite the history
The initial commit on the Alias repository, which was named Spectrecoin at that time was this one:

```
commit aa80c2023c2ab37a38722267f399e30bc3e516aa
Author: lulworm <lulworm@gmail.com>
Date:   Sun Oct 30 21:28:58 2016 +0000

    Initial Commit
```
To find the connecting point in time with our ancestor project [ShadowCash](https://github.com/shadowproject/shadow), we need to find the last commit in time on their repository before the first commit on our repository. As the whole refactoring from *Shadow* to *Spectrecoin* might take some time it is possible, that the last Shadow commit in the timeline is *not* the state which was used as the base for the fork.