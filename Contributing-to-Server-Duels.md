This wiki page is intended to walk developers through the process of contributing to Server Duels. This will walk you through everything from staging changes to creating a pull request to be merged into our `development` branch.

First create a feature branch off of `development`. The branch name should be prepended with the developer's name and the associated JIRA item's number.

```
git checkout development
git branch dom-DUELS-10-short-title-of-feature
```

You will need to publish this branch the first time you push up commits on it to the Server Duels repository.

```
git push --set-upstream origin dom-DUELS-10-short-title-of-feature
```

Once you've finished developing this feature, open a pull request to merge your feature branch into `development`. This will require one approving review from one of the other developers of Server Duels. 
