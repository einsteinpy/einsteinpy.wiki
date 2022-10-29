A collection of general EinsteinPy development tips. Interested folks are recommended to read [CONTRIBUTING](https://github.com/einsteinpy/einsteinpy/blob/main/CONTRIBUTING.rst) before reading this.

Table of Contents
-----------------
1. [General tips](#general-tips)
2. [Before you push](#before-you-push)
3. [After you push](#after-you-push-proceed-with-caution)
4. [When your PR is ready to be merged](#when-your-pr-is-ready-to-be-merged)
5. [After your PR is merged](#after-your-pr-is-merged)
6. [Bonus](#bonus-how-to-build-docs-cross-platform)

General tips
------------
* Always create a new branch for every "topical" change. For example, if you are fixing two unrelated issues, create two separate branches and open two separate pull requests to `upstream/main`. In general, it is not recommended to make changes to `main` directly.
* [Jupyter Lab or Jupyter Notebook](https://jupyter.org/) is a nice way to quickly prototype and test changes.


Before you push
---------------

* After you have made changes, and before you push, don't forget to run these:

| Command | What it does | Relevance |
|:-:|:-:|:-:|
| `tox -e reformat` | Reformats the code to PEP8 standards | Helps pass style checks (except `mypy` issues, but those are rare) |
| `pytest --cov-report=term-missing --cov=einsteinpy`| Runs all the tests and returns the overall coverage with line numbers, that haven't been covered | Helps pass coverage checks |
| `radon cc` | Produces Cyclomatic Complexity scores and ranks | Helps with CodeFactor and CodeClimate checks |

You will need to have `tox`, `pytest` (& `pytest-cov`) and `radon` installed, which can be done easily via `pip`. Also, usually you can skip `radon`, if you feel, your code additions are not too complicated. Learn more [here](https://docs.codeclimate.com/docs/cyclomatic-complexity).

Also, if you have added some new classes or functions, that should be "publicly visible", add them to the `__all__` variable in the corresponding `__init__.py` files.

After you push (Proceed with caution)
-------------------------------------
It's quite possible that after making changes, adding tests and tweaking little things, you end up with many commits. Most of those commits can usually be combined and we would prefer to keep our commit history clean and concise. There are two ways (or rather 1 proper way and 1 "hack") to deal with this:
1. (Proper way) `squash` or `rebase`: @shreyasbapat has written a nice and short intro to squashing commits, that can be found [here](https://github.com/einsteinpy/einsteinpy/wiki/How-to-refactor-commits).
2. ("Hack") `amend` last commit: This effectively replaces your last commit in the commit history. Please read [this guide and associated warnings](https://docs.github.com/en/free-pro-team@latest/github/committing-changes-to-your-project/changing-a-commit-message), before following the steps below. <u>NOTE: `git amend` changes the commit history (almost) irrevocably. So, this should be used in moderation. Always make a new commit for any major change. Only group together similar (minor) changes in a `amend` or even in a `rebase`.</u> Anyway, to amend a commit, do the following:
    * Make sure, you are _not_ ❌ making changes on `main`. It's always recommended to create a new branch for any major change and then open a PR to `upstream/main`. If you are on `main`, please create and transfer your changes to another branch.
    * Push at least 1 normal commit first.
    * For any commit afterwards, you can amend/replace the last commit like so:
        * `git add .`
        * `git commit --amend -m <commit message here>`
        * `git push -f` (Force pushing alters commit history and can be dangerous too)

When your PR is ready to be merged
----------------------------------
We need to [maintain a CHANGELOG](https://keepachangelog.com/en/1.0.0/) for every release, we make. As such, when your PR is marked ready to be merged, add short lines about the corresponding changes/fixes to the CHANGELOG [here](https://github.com/einsteinpy/einsteinpy/blob/main/CHANGELOG). Also, add your GitHub name under "CONTRIBUTORS" in the same file.

After your PR is merged
-----------------------
Great job 🎊🎊. Your PR just got approved & merged. Now how do you ensure your local `main` branch is up-to-date with `upstream/main`? Like so:
* `git remote add upstream https://github.com/einsteinpy/einsteinpy.git` - Set up `upstream`.
* `git fetch upstream` - Get the remote repo with all its changes and branches.
* `git checkout main` - Switch to `main`.
* `git merge upstream/main` - Merge remote changes with local repo.
* `git push origin main` - Push changes to `origin` (so that these changes show up on GitHub Web).

And now, you are all set to create another branch and contribute further to EinsteinPy. Have fun coding 😀!

---
### Bonus: How to build `docs` (Cross-platform)

* For building docs on *nix / Windows:
    1. Run `pip install Sphinx nbsphinx jupyter_sphinx`
    2. `cd` to `einsteinpy/docs/`
    3. Run `sphinx-build -b html source build`
    4. `cd build`
    5. `python -m http.server 1234 --bind 127.0.0.1`. This should open the built documentation website in a web browser.