# How to Publish a new version. 

1. Bump the `_LibZipSharpNugetVersion` MSbuild property in LibZipSharp.props to the next version. This can be done in the PR if the plan is to release that PR directly. Or submit a separate PR with the version bump if multiple commits are going to be published.
2. Make sure the master build is green. https://devdiv.visualstudio.com/DevDiv/_build/latest?definitionId=11678&branchName=master
3. Create a `tag` for the release

```shell
git checkout master
git pull origin master
git tag x.x.x
git push --tags
```

4. Wait for the tag Pipeline to build. Make sure its green.
5. Goto the Pipelines [Page](https://devdiv.visualstudio.com/DevDiv/_build?definitionId=11678&_a=summary) for LibZipSharp and note the build number for the tag. It should be in the form YYYYMMDD.XX
6. Goto the Releases [Page](https://devdiv.visualstudio.com/DevDiv/_release?_a=releases&view=mine&definitionId=1877) and click the "Create release" button. 
7. Select the version to release. By default it will select the latest successful build. This will usually be the tag you just created. 
8. Fill in the Comment. Usually just "Version X.X.XX" then click "Create"
9. Click on the newly created release. 
10. Hover over the "NuGet Publish" Stage and click the "Deploy" button. 
11. "Deployments" need to be approved. A new "Approve" button should appear where the "Deploy" button was. Click it. 
12. That should be all. The new Version should end up on NuGet.org in a few hours.