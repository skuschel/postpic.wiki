# Creating a new release

In order to create a new release, follow those steps:

1. Bump to the new Version in the sourcecode and commit.
1. Tag the new commit:  
  `git tag -a vX.Y.Z`
1. push to github:  
  `git push --tags`
1. register the new version on pypi:  
  `./setup.py register`
1. upload the files to pypi:  
  `./setup.py sdist upload`
1. Goto Github and click on "draft new release"
