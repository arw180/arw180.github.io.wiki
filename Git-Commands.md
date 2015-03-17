# Git Commands
Workflows: https://www.atlassian.com/git/tutorials/comparing-workflows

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

## Undo
