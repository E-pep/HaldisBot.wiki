# Github Branches
The master branch should *always* be working, and without bugs. This means that neither incomplete nor untested files should be pushed onto the master branch.

To experiment or implement certain features, branches can be used. This is a kind of mini repo which is a copy of the current state of the master branch on creation, but then can be changed without affecting the master branch. When done, the branch can be merged back with the master.  

## Creating a branch in git bash
To create a new branch (_branchname_):

`$ git branch branchname`

De branch _branchnaam_ is nu gecreëerd, maar we zitten er nog niet op te werken.

To switch to the branch on which you want to work:

`$ git checkout branchname`

Or execute the commands above at once:

`$ git checkout -b branchname`

## Working on a branch
As usual: _pulls_, _adds_, _commits_ en _pushes_.

## Merging a branch 
To merge back with master:
* Do final commit
* `$ git checkout master`
* `$ git pull`
* `$ git merge branchname`
* `$ git push`