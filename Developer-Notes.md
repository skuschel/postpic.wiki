# Creating a new release

In order to create a new release, follow those steps:

1. Bump to the new Version in the sourcecode and commit.
1. PR on master (wait for CI and merge)
1. Pull the master to your local repo and check it out.
1. Tag the new commit with an **annotated** tag:  
  `git tag -a vX.Y.Z`  
  For some reason v0.3.0 failed on next command saying that 0.3. is not valid because of the trailing `.`. 
1. upload the files to pypi:  
  `./setup.py sdist upload`
1. push the tag to github:  
  `git push --tags`
1. Goto Github and click on "draft new release". Use the markdown from the CHANGELOG.md as the description of the release.
