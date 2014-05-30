**How to sync my fork with source project ?**

`git remote add upstream https://github.com/pi-engine/pi.git` # Assigns the original repo to a remote called "upstream"

**How to sync the upstream with my fork ?**

`git fetch upstream` # Pulls in changes from the source project repo not present in your fork repository, without modifying your local files. Allows you to review first.

`git fetch upstream --tags` #If the project has tags that have not merged to master

`git merge upstream/develop` # merge fetched [develop] branch changes into your forked repo.

To know more [GitHub Help /working with upstream](https://help.github.com/categories/18/articles)

**How to fix my upstream that does not work anymore ?**

In most cases, it's because you deleted your fork. Upstreams are not deleted when deleting forks, you have to Reset it.

`git remote -v` : list all remotes urls for origin and master, for each fetch and pull methods

`git remote set-url upstream [YOUR URL]` : set the upstream url (source project repository) again 

**what are upstream, origin, local ?**

* upstream : the original project repo on github `https://github.com/pi-engine/pi' = master files
* origin : your forked repo on github `https://github.com/<your-account>/pi` = copy files
* local : your clone of your forked repo, on your laptop/desktop = working files

your goal is to follow up changes across repos, and apply them when needed after validation, to be up to date.

**How to select what commit i add in a pull request?**

**How to update an open Pull Request ?**

If the Pull Request is still opened, you can update it buy simply creating another pull request, it will add your commits to to existing open pull request.
In most case, the team accepts your pull request except few commits. You just have to fix or to revert and create a new pull request, that will update automatically the opened existing pull request.

**What is a rebase**

* Make sure that you're on your master branch:

`git checkout develop`

* Rewrite your develop branch so that any commits of yours that aren't already in upstream/develop are replayed on top of that other branch. This rewrite the history of your master branch.

`git rebase upstream/develop`

 * Force the push in order to push it to your own forked repository on GitHub

`git push -f origin master`


**How to ** 


## Other good resources
* [managing remotes](https://help.github.com/categories/18/articles)
* [collaborating](https://help.github.com/categories/63/articles)
* [Official Cheat Sheet](https://help.github.com/articles/git-cheatsheet)
* [Another Cheat Sheet Tips List](https://github.com/tiimgreen/github-cheat-sheet)
* [Visual Cheet Sheet](https://github.com/blog/104-visual-cheat-sheet)
* [Using Git](https://help.github.com/categories/19/articles)