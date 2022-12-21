![](https://thanos.savoirguinee.com/content/images/size/w2000/2021/03/gitflow.png) 

The following is an example of the commands to use with git-flow

## Git Flow Branch Names
* Production release: [main]
* Development release: [dev]
* Feature branch: [feature/]
* Bugfix: [bugfix/]
* Hotfix branch: [hotfix/]
* support branch: [client/]
* version: [v]

## Git Flow Commands
<pre>
$ git flow init

$ git flow feature start feature_branch     # Create a new branch named "feature_branch"
$ git flow feature finish feature_branch    # Merge the changes in "feature_branch" into "develop"

$ git flow bugfix start feature_branch     # Create a new branch named "feature_branch"
$ git flow bugfix finish feature_branch    # Merge the changes in "feature_branch" into "develop"

$ git flow release start 0.1.0              # Create a release branch with version v0.1.0
$ git flow release finish '0.1.0'           # Merge the changes in "release/0.1.0" into "main"

$ git flow hotfix start hotfix_branch       # Create a hotfix branch named "hotfix_branch"
$ git flow hotfix finish hotfix_branch      # Merge the changes in "hotfix_branch" into "develop" and "main"

$ git flow client start hotfix_branch       # Create a hotfix branch named "hotfix_branch"
$ git flow client finish hotfix_branch      # Merge the changes in "hotfix_branch" into "develop" and "main"

</pre>

<pre>
$ git flow init

$ git flow feature start [name]
$ git flow feature finish [name]
$ git flow feature publish [name]
$ git flow feature pull [name]

$ git flow bugfix start [name]
$ git flow bugfix finish [name]
$ git flow bugfix publish [name]
$ git flow bugfix pull [name]

$ git flow release start [name]
$ git flow release finish [name]
$ git flow release publish [name]
$ git flow release pull [name]

$ git flow hotfix start [name]
$ git flow hotfix finish [name]
$ git flow hotfix publish [name]
$ git flow hotfix pull [name]

$ git flow client start [name]
$ git flow client finish [name]
$ git flow client publish [name]
$ git flow client pull [name]

</pre>
