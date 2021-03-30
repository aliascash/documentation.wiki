# Alias development history reunion

**WIP, not finished yet!**

The project was started back in 2016. The initial commit was aa80c202, which was unfortunately performed exactly as that: An initial commit on an empty respository instead of a modifying commit on a forked repository. So we have had no real connection to our ancestor projects, from which our project was forked content wise.

To fix this we performed some changes on the project structure, which will be explained here.

## Find used code base on ShadowCash repository
The initial commit on the *Alias* repository, which was named *Spectrecoin* at that time, was this one:

```
commit aa80c2023c2ab37a38722267f399e30bc3e516aa
Author: lulworm <lulworm@gmail.com>
Date:   Sun Oct 30 21:28:58 2016 +0000

    Initial Commit
```

To find the connecting point in time with our ancestor project [ShadowCash](https://github.com/shadowproject/shadow), we need to find the last commit in time on their repository before the first commit on our repository. As the whole refactoring from *Shadow* to *Spectrecoin* might take some time it is possible, that the last Shadow commit in the timeline is *not* the state which was used as the base for the initial commit.

So we checked the last commits on the ShadowCash master branch backwards in time before 2016-10-30. In a graphical view it looks like this:

 ![Shadow history](images/HistoryReunion01.png)

The highlighted commit on top, [27ce3db0 from 2016-10-28 08:24](https://github.com/shadowproject/shadow/commit/27ce3db0) is the last commit before our initial commit time wise. But this commit already contains changes, which are not on our initial commit by lulworm. A source comparison backwards in time showed, that the commit [a623878a from 2016-10-17 12:44](https://github.com/shadowproject/shadow/commit/a623878a) was the first one, which introduced changes, which are _not_ on our initial commit. The conclusion is, that the previous commit [436f3329 from 2016-10-08 10:08](https://github.com/shadowproject/shadow/commit/436f3329) must be the code base lulworm has used for the initial commit.

## Reconnect our history with ShadowCash history

The *reconnect* of our history with the ShadowCash history requires some special Git steps. Beside default Git functionality one extension is used: [git-filter-repo](https://github.com/newren/git-filter-repo). This extension is exactly for operations on the Git history. For more details see the linked webpage.

**As a result of this reunion all Git hashes of our own history will change!** How we handle this will be explained later.

The following tasks were performed:

```
git clone --bare https://github.com/aliascash/alias-wallet.git
cd alias-wallet.git
git remote add shadowcash https://github.com/shadowproject/shadow.git
git fetch shadowcash
git replace aa80c2023c2ab37a38722267f399e30bc3e516aa --graft 436f3329497a9badc5dd22ed746a8a42bfbc44ce 
git filter-repo \
    --refs \
    436f3329497a9badc5dd22ed746a8a42bfbc44ce..HEAD \
    $(for i in $(git branch | sed 's/[*]//g') ; do echo 436f3329497a9badc5dd22ed746a8a42bfbc44ce..${i} ; done) \
    $(git tag -l) \
    --force
```

### Step by step explanation
The first four steps are streight forward:
* Clone Alias repo as a bare repo
* Add 2nd remote *shadowcash* and fetch it

Now the tricky part starts:

```
git replace aa80c2023c2ab37a38722267f399e30bc3e516aa --graft 436f3329497a9badc5dd22ed746a8a42bfbc44ce 
```

This cmd will advise Git to replace commit aa80c202, our first commit in 2016, by a graft commit based on 436f3329 as we determined above. At this point we have connected our first commit to the determined previous commit of the ShadowCash code base. See [git replace documentation](https://git-scm.com/docs/git-replace) for further details. Now the recalculation of all following hashes must be done. Additionally all existing branches and tags must be handled properly. So the next step was the usage of `git filter-repo`:

```
git filter-repo \
    --refs \
    436f3329497a9badc5dd22ed746a8a42bfbc44ce..HEAD \
    $(for i in $(git branch | sed 's/[*]//g') ; do echo 436f3329497a9badc5dd22ed746a8a42bfbc44ce..${i} ; done) \
    $(git tag -l) \
    --force
```

`git filter-repo --refs` expects revision ranges and tags to handle:
* The first entry is the the range starting at 436f3329 up to HEAD.
* The second step is a shell onelines, which extracts all branch names and creates an entry for each of them in the form `436f3329..<branch-name>`. The sed statement in there is used to remove the marker of the current branch.
* The third entry creates the list of all tags

After these steps were done, the new reunited history looks like this:

 ![Reunited history](images/HistoryReunion02.png)

The technical part of the history reunion is finished at this point. The next steps handle this refactoring on Github.

## Changes on Github
tbd...
