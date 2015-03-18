# Git Commands
* Workflows: https://www.atlassian.com/git/tutorials/comparing-workflows
* Commit Conventions: https://github.com/ajoslin/conventional-changelog/blob/master/CONVENTIONS.md
* Rebase vs Merge: https://www.atlassian.com/git/tutorials/merging-vs-rebasing/workflow-walkthrough
* The Golden Rule of Rebasing: Never rebase public branches used by others
* Except very rare circumstances, the only acceptable time to force-push is on feature branches made public for backup or situational awareness purposes
* 

## Important setup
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
* Catch up your feature branch to the latest
`git pull; get rebase master`
* Prepare to issue PR - cleanup
`git rebase -i HEAD~5` (or however many commits you have). Use reword, fixup
* Issue PR, comment on PR, merge PR to master: GitHub
* Delete a local branch
`git branch -d issue-123-my-feature`
* Delete a remote branch
`git push origin --delete issue-123-my-feature`

### Merge Conflicts


## Undo
