
First, [visit the repository](https://github.com/CivicKnowledge/ambry) and fork it into your own repo. 

Then, clone it to your workspace and setup the upstream. 

```
$ git clone https://github.com/<username>/ambry.git
$ git remote add upstream https://github.com/CivicKnowledge/ambry.git
$ git fetch upstream 
$ git checkout -b develop origin/develop # Mult remotes, so must specify one
```

Now your local develop branch is connected to the origin ( your repo ) and in synced with the upstream ( The CivicKnowledge repo )

## Work on a feature

To work on a feature, create a feature branch, do the work, then commit. Switch to your devlop branch and merge back in. **Be sure to put the issue number in both the branch name and commit comment. **

```
$ git checkout -b myfeature_#<issueno> develop
# Work, work, work
$ git commit -a -m'Finished myfeature for issue #<issue_no>'
$ git checkout develop
$ git merge --no-ff myfeature
$ git branch -d myfeature # Optional; its only in your repo. 
$ git push origin develop # 'git push' probably ok. 
```

Now, your work is back in github, in your repository. The only thing left to do is issue a pull request. Usually, this involves:

1. Visit your repo page for ambry ( Your fork ) 
2. Switch to the develop branch
3. Click the grey 'Pull Request' link

![](https://civicknowledge.box.com/shared/static/zww0lu0ofgzok8i6l6peml2qw4sh84ca.png)






