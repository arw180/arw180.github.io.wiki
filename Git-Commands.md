# Git Commands
* Workflows: https://www.atlassian.com/git/tutorials/comparing-workflows
* Commit Conventions: https://github.com/ajoslin/conventional-changelog/blob/master/CONVENTIONS.md
* Rebase vs Merge: https://www.atlassian.com/git/tutorials/merging-vs-rebasing/workflow-walkthrough
  * merge commits: good on master, develop, or longer-lived branches. bad everywhere else
* The Golden Rule of Rebasing: Never rebase public branches used by others
* Except very rare circumstances, the only acceptable time to force-push is on feature branches made public for backup or situational awareness purposes
* Remotes are simply an alias that store the url of repositories. You can see what url belongs to each remote by using `git remote -v`. `origin` is the default name of the default remote 

## Important setup
* Ensure your git is up to date
`git --version`
* Setting a value
`git config --global <setting> <value>`
* Getting a value
`git config <setting>`
* Get all config values
`git config --list`
* Settings:
  * user.name
  * user.email
  * core.editor
  * push.default (=simple)
  * difftool.prompt (=false)
  * diff.tool
* aliases (set in `~/.gitconfig`)

## Day to Day
* Create a new branch
`git checkout -b issue-123-my-feature`
* Push your branch to the remote (for backup and sharing) and track it
`git push -u origin issue-123-my-feature`
* Catch up your feature branch to the latest
`git pull; get rebase master`
* Prepare to issue PR - cleanup
`git rebase -i HEAD~5` (or however many commits you have). Use reword, fixup
* Issue PR, comment on PR, merge PR to master: GitHub
* If you do merge to master manually (`git merge issue-123-my-feature --no-ff`), be sure to use the `--no-ff` flag to prevent a potential fast-forward merge. For a graphical explanation of the difference: http://i.stack.imgur.com/FMD5h.png
* Delete a local branch
`git branch -d issue-123-my-feature`
* Delete a remote branch
`git push origin --delete issue-123-my-feature`

### Merge Conflicts
* How to read merge conflict markers: https://wincent.com/wiki/Understanding_Git_conflict_markers
  * top half is the branch you're merging **into**, bottom half is from the commit you're trying to merge in
  * for a a `git pull`, top half is your local changes, bottom half is remote changes
  * for a `git rebase master` (effectively merging your local changes into master), top half shows upstream changes, bottom half shows your local changes

## Branch Naming Conventions
* develop and master for historic branches
* issue-###-helpful-text for feature branches
* release-0.1.2 for release branches
* hotfix-### for hotfix/maintenance branches

## Creating a Release
1. bump the version in `package.json` or whatever else keeps track of the version
2. `git commit -am "update version"; git tag -a "v1.2.3"; git push --follow-tags` (this will only push tags referencing commits on the branch being pushed)

## Undo Things
* to revert a single commit (creates a new commit that is the inverse of the one provided)
`git revert <commit>`
* reset to latest from origin (also used to update a local branch when remote history was changed)
`git fetch --all; git reset --hard origin/<branch>`
* reset your branch to a given commit
  * `git reset --hard <commit>` OR 
  * `git reflog; git reset --hard HEAD@{#}`
* remove all files from staging (replace `--` with filename to unstage a file)
`git reset HEAD -- .`
* move commits from one branch to another one
  * create a new branch from the current one and then reset the other branch to the last desired commit (for example, if you made commits on master that should have been made on a feature branch)
* reset changes to a file
`git checkout -- <fileName>`
* modify the previous commit message
`git commit --amend`
* declare branch bankruptcy (move changes from one branch to a new branch, collapsed into a single commit)
  * git checkout master
  * git checkout -b cleaned_up_branch
  * git merge --squash private_feature_branch
  * git reset

## Other Useful Stuff
* Stash changes
  * `git stash`
  * `git stash pop`
* checkout a remote branch
`git checkout -b <localBranchName> origin/<remoteBranchName>`
* who f'ed it up?
`git blame`

## Diffs and Logs
* notation: <rev1>..<rev2>
  * Include commits that are reachable from <rev2> but exclude those that are reachable from <rev1>. When either <rev1> or <rev2> is omitted, it defaults to HEAD
* view a commit and its changes
`git show <commit>`
* Show commits on local feature branch not yet on master
`git log origin/master..HEAD`
* show commits on origin/master that aren't on a feature branch yet
`git log HEAD..origin/master`

## Other Git Tools
* git grep - grep in tracked files
* gitk - GUI for viewing history
* TODO: cherry-pick

