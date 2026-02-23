**************************************************************************************************************************************************
Setup & Config :

Create a new directory.
            $ mkdir git-practice

git init - Tells that the directory is now a git repository.
            $git init

git config --global user.name - Changes the commit user name.
            $ git config --global user.name "savikanade123"

git config --global user.email - Changes the commit user mail.
            $ git config --global user.name "savikanade123@gmail.com"


**************************************************************************************************************************************************
Basic workflow :

Either copy a file from other directory or create a new file.

New file in repo.
            $ touch test.txt

git add - Adds the file in staged mode of git repo.
            $ git add test.txt

git commit - This line commits the changes in your git repo with a meaningful message.
            $ git commit -m "Initial Commit"


**************************************************************************************************************************************************
Viewing Changes :

git status - This command shows the update/changes/status of your git repo.
            $ git repo

git log - It shows all the information regarding your repo such as who has commited (username & email), Head (in which branches changes has been done & i points to the latest branch).
            $ git log



**************************************************************************************************************************************************
Branching commands :

git branch - Lists all the branches.
            $ git branch

Create a new branch.
            $ git branch feature-1

Switch between branches.
            $ git switch feature-1 

Create a new branch and switch to it in a single command.
            $ git checkout -b feature-2

Delete a branch.
            $ git branch -D feature-2



**************************************************************************************************************************************************
Git Remote Workflow Commands :

git clone - You can clone the new remote repository to your local.
            $ git clone remote_https_url

git push - It uploads your local commits to a remote repository (like GitHub).
            $ git push origin main

git remote - It shows the remote repositories connected to your local Git repo.
            $ git remote -v

git pull - It downloads changes from a remote repository and merges them into your current branch.
            $ git pull origin main

git fetch - It downloads changes from the remote repository but does NOT merge them into your current branch.
            $ git fetch



**************************************************************************************************************************************************
Advanced git commands :

Rebase - Rebase reapplies commits from one branch onto another branch, rewriting history to create a linear commit structure.
	        $ git rebase branch_name

Merge - Merge combines changes from one branch into another by creating a new commit that joins both histories.
	        $ git merge branch_name

Stash - Stash temporarily saves uncommitted changes (staged + unstaged) so you can work on something else without committing.
	        $ git stash

stash pop -Stash pop restores the most recently stashed changes and removes them from the stash list.
	        $ git stash pop

Squash - Squash combines multiple commits into a single commit.
	        $ git rebase -i HEAD~3
	            Then change:
	            pick
	            to:
	            squash

Cherry-pick - Cherry-pick applies a specific commit from one branch onto another branch.
	        $ git cherry-pick commit-id

Reset - Reset moves the branch pointer (HEAD) to a previous commit, optionally modifying the staging area and working directory.
		Types -
				--soft → keeps staged changes
						$ git reset --soft commit-id
				--mixed → keeps unstaged changes
						$ git reset —mixed commit-id
				--hard → deletes changes
						$ git reset —hard commit-id


Revert - Revert creates a new commit that undoes the changes of a previous commit without rewriting history.
	        $ git revert commit-id


**************************************************************************************************************************************************
GitHub commands :

gh api - Makes raw GitHub REST API calls directly from terminal.
            $ gh api repos/username/repo_name

gh gist - Create and manage GitHub Gists.
            $ gh gist create script.sh

gh release - Create and manage GitHub releases.
            $ gh release create v1.0.0 --notes "Initial release"

gh alias - Create custom shortcuts.
            $ gh alias set prs "pr list --state open"
            $ gh prs

search repo - Search GitHub repositories from terminal.
            $ gh search repos repo_name


**************************************************************************************************************************************************
