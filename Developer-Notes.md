# Creating a new release

In order to create a new release, follow those steps:

1. Update CHANGELOG.md and send a pull request to master.
1. Merge the pull request into master.
1. Pull the master to your local repo and check it out.
1. Tag the commit with an **annotated** tag:  
  `git tag -a vX.Y.Z`  
  Do not use trailing zeros (Use `v0.3` instead of `v0.3.0`).  
  Use the markdown from the CHANGELOG.md as the description of the tag.
1. Build the project to create the sdist and wheel under `dist/`.
1. upload the files to pypi:  
  `twine upload --repository pypi dist/*`
1. push the tag to github:  
  `git push --tags`
1. Goto Github and click on "draft new release".  
  Use the markdown from the CHANGELOG.md as the description of the release.
