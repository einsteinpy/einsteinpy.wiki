When submitting a pull request to EinsteinPy, we may ask that you squash your commits before we merge as it sometimes creates unnecessary commits for tasks worth 1 or 2 commits.

Some applications that interact with git repos will provide a user interface for squashing. Refer to your application's document for more information.

If you're familiar with Terminal, you can do the following:

* Make sure your branch is up to date with the master branch.
* Run `git rebase -i master`.
* You should see a list of commits, each commit starting with the word "pick".
* Make sure the first commit says "pick" and change the rest from "pick" to "squash".
-- This will squash each commit into the previous commit, which will continue until every commit is squashed into the first commit.
* Save and close the editor.
* It will give you the opportunity to change the commit message. 
* Save and close the editor again.
* Then you have to force push the final, squashed commit: `git push --force-with-lease origin`.

Squashing commits can be a tricky process but once you figure it out, it's really helpful and keeps our repo concise and clean.

Also, we would ask you to rebase your branch. Rebasing means playing your changes(commits) on top of the new commits on the master branch. This is because, while you were working on your change, the master branch may also have incorporated new changes. Rebasing keeps our commit history linear and clean.

Steps to rebase : 
* `git remote add upstream https://github.com/einsteinpy/einsteinpy.git` if you don't have `upstream` set.
* `git fetch origin master`
* `git switch master`
* `git rebase upstream/master`
* `git switch <your branch name>`
* `git rebase master`

Shamelessly inspired by : https://github.com/wprig/wprig/wiki/How-to-squash-commits