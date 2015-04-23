# TLDR

1. Fork the project. When I see the fork, I'll add you to the Github team. 
2. For each issue, Assign the issue to yourself, then create a branch off of develop in your own repo. 
3. When done, merge back to your own develop branch.
4. Commit to your own repo. Push back to your own github origin. 
5. Issue a Pull request back to CivicKnowledge:develop to  submit the work. 

# Basic Workflow

I'd like to use the [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), but the earlier flow that this is based on has [a better description with more examples](http://nvie.com/posts/a-successful-git-branching-model/). 

I haven't reviewed them both in enough detail to determine if there are incompatibilities, but I suspect that you can use either. 

# Forks, Branches and Pull Requests

When working on the project, the first thing you should do is fork the project and then clone to your workspace. You'll work entirely in your environment, then

# Getting upstream changes. 

Before beginning work on an issue, you'll want to synchronize with the master develop branch. To do this, you'll need to set a remote for the upstream. [Github has a good overview](https://help.github.com/articles/configuring-a-remote-for-a-fork/) but more specifically, in your own fork of Ambry: 

```
$ git remote add upstream https://github.com/CivicKnowledge/ambry.git
```

Then you can fetch from the upstream, switch to the develop branch, and merge from the upstream:
```
$ git fetch upstream
$ git checkout develop
$ git merge upstream/master
```

Now, your develop branch will be in sync with the upstream CivicKnowledge branch, and you can [work on your feature branch](http://nvie.com/posts/a-successful-git-branching-model/#feature-branches).






