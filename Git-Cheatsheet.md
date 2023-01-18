![Git logo](https://upload.wikimedia.org/wikipedia/commons/2/29/Git-Logo-2Color.png)

## Description
Major commands that are needed to get started with Git.  There are obviously a lot more commands available, so look at the official Git documentation to get more information.

## Installation of Git
1. Install the most recent version of Git v 1.39 (as of December 2022) 
2. Copy [git-prompt.sh](https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh) to your home directory <code> ~/.git-prompt.sh </code>.
3. Call the <code> ~/.git-prompt.sh </code> from your <code> ~/.bashrc </code> file.  See instructions inside of the <code>git-prompt.sh</code> file.

<pre>
$ sudo add-apt-repository ppa:git-core/ppa
$ sudo apt install git
$ git --version
</pre>

* <code>~/.gitignore-global</code> is your global gitignore file.
* <code>~/MyProjectInGit/.gitignore</code> is your gitignore file for your specific project.

## Configure your Git environment.
Here are some basic global configurations which are needed for most Git environments.

<pre>
$ git config --global user.name “[firstname lastname]”
$ git config --global user.email “[valid-email]”
$ git config --global color.ui auto
$ git config --global core.excludesfile ~/.gitignore-global
$ git config --global init.defaultBranch main
$ git config --list
</pre>

## Initialize a project to use Git
These are the commands to initialize a new project that you want under the control of Git.
<pre>
$ mkdir ~/Projects/git-tutorial
$ cd ~/Projects/git-tutorial
$ git init
$ git status
$ touch .gitignore
</pre>

In the code part of this tutorial, there are a few files you can work with.  Just download them and move them into the project directory that you want to be controlled by Git. 

## Push local repo to GitHub

<pre>
$ git remote -v          # See if any remote repositories are associated with this local repository.
$ git remote remove origin   # removes online repository associated with "origin" (default name used for remote repositories)
$ git remote add origin https://github.com/ilovegit/git-tutorial

$ git push -u origin main     # only pushes your "main" branch, even if you have other branches.
# At this point you will see two prompts:
# username (GitHub username)
# password (GitHub token for your repository, not your github password).

$ git push -all         # pushes all branches to origin (github)
</pre>

Now your local github is in synch with your remote repository.  If you did things manually through the GUI (for example, updating your
README.md file, it will give you an error, because the files do not match (there were changes at both the local and the remote locations).

But these tutorial notes are not going to go into details about fixing that.

In your local git configuration settings, the "user.email" should match your email that you have on github.  

The "user.name" does not need to match.
