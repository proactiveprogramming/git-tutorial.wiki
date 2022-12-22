
## How do I go back to a specific version?

<pre>
$ git reflog
$ git reset HEAD@{index}
</pre>

Index is a number.
The curly braces "{}" are part of the command and must be included.

## How can I make one small change without having a whole revision in the history?

<pre>
$ git add <file or files or .>
$ git commit --amend --no-edit
</pre>

The last commit contains the amended change.  This is fine for your working branch (eg. "Bugfix-x or Feature-x), but it is not good for the "dev" or "main" branch.

## How do I change the message on my last commit

<pre>
$ git commit --amend
</pre>

Follow the prompts to change the commit message.

## How do I move a commit from the "main" branch to a "Feature-x" branch

<pre>
$ git branch Feature-x
$ git reset HEAD~ --hard
$ git checkout Feature-x
</pre>

The commit now lives in the Feature-x branch.

This only works if it the previous version.  If there have been other commits past your commit, you will have to use "git reset" command.

## How to I move to a commit to a different branch

<pre>
# undo the last commit.  You are on branch "Feature-1"
$ git reset HEAD~ --soft
$ git stash # Stores the commit to temporary memory
# move to the correct branch.
$ git checkout Feature-2
$ git stash pop # pops the commit from the temporary memory.  Puts the files into your local directory.
$ git add <file or files>
$ git commit -m "this is saved to where I wanted it to be saved"
</pre>

or 

<pre>
$ git checkout Feature-2
$ git cherry-pick Feature-1
$ git checkout Feature-2
$ git reset HEAD~ --hard
</pre>

## How do I uncommit from 5 commits ago
<pre>
$ git log
$ git revert Feature-1@{index}
</pre>

## How to undo changes to a file
<pre>
$ git log
$ git checkout [saved hash] -- path/to/file
$ git commit -m "Wow, you don't have to copy-paste to undo"
</pre>

## Synch with remote repository

<pre>
# get the lastest state of origin (remote repository)
git fetch origin
git checkout dev
git reset --hard origin/dev
# delete untracked files and directories
git clean -d --force
# repeat checkout/reset/clean for each borked branch
</pre>



