Welcome to the JapanFoodApp wiki!
===

Welcome to the gretzky wiki!
** PLEASE MAKE SURE TO READ THIS **
Working with git is supposed to be easy, and must of the times it is. However, since there are many commands that can be used and different way of working with git , it can therefore be challenging in the begining. Therefor, make sure to follow the path and don't leave it!

Routine when using git

When I use git as part of my development routines I make sure to commit often, push the changes and pull updates at least daily.

Always commit your code locally when finishing of a reasonable amount of work. DO NOT commit every change you make while working on a task.
Always be prepared to switch work task and code branch.
Use the correct format on the commit messages
Setting up a repository

When ever setting up a new local repository the "git clone" command should be used:

_git clone git@github.com:Dialing/gretzky.git_

This is how we have to do it on all the Web Servers for now.

Working with branches

Please look here for an explanation on the branches used. Before starting developing, fixing defect or whatever affects our code you must know what branch to conduct the work in. If you are uncertain make sure to check with Tobias before starting. This is very important.

Creating a new local branch

We create new branches when we a, start working on a new feature or b, start preparing a new release.

Make sure you have the correct branch checked out locally _git checkout master_
Make sure that you have the correct version _git pull_
Create the new branch _git checkout -b new_branch_name_ You have now created a new local branch, i.e. your are the only one that knows about this branch, and switch to it.
Making a local branch remote

To be able to collaborate on the source the local branch must be available remotely. This can be achieved by issuing: git push -u origin _branchname_

Checking out an existing remote branch

To check out a remote branch all you have to do is(Valid for Git >=1.6.6.): git checkout _branchname_ What this means it that whenever you create a local branch it will actually track a remote branch if one already exists with the same name.

WARNING