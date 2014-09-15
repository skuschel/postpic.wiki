# Contributing

First you have to be familiar with [git](http://git-scm.com/). Its a distributed version control system created by Linus Torvalds (and more importantly: he is also using it for maintaining the linux kernel). There is a nice introduction to git at [try.github.io/](http://try.github.io/), but in general you can follow the bootcamp section at [https://help.github.com/](https://help.github.com/) for your first steps.

## The Workflow

The typical workflow should be:

  0. [Fork](https://help.github.com/articles/fork-a-repo) the PostPic repo to your own GitHub account.
  0. Clone from your fork to your local computer.
  0. Implement a new feature/bugfix/documentation/whatever commit to your local repository. It is highly recommended that new features will have test cases.
  0. Make sure all tests are running smoothly (the `run-tests` script also involves pep8 style verification!)
  0. push to your fork and create a pull request to merge your changes into the codebase.

## Coding and general remaks

  * You should make sure, that the `run-tests` script works properly on EVERY commit. To do so, it is HIGHLY RECOMMENDED to add the `pre-commit` script as the git pre-commit hook. For instructions see [pre-commit](../blob/master/pre-commit).
  * The Coding style is according to slightly simplified pep8 rules. This is included in the `run-tests` script. If that script runs without error, you should be good to <del>go</del> commit.
  * If your implemented feature works as expected you can set the pull request to the master branch. Additional branches should be used only if there are unfinished or experimental features.



