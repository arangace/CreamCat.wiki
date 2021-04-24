# Working with GitHub in VS Code

Reference: https://code.visualstudio.com/docs/editor/github

## Editor integration

### Hovers

@user, #issue, full GitHub issue URLs, and repository specified issues.

### Suggestions

User suggestions are triggered by the "@" character and issue suggestions are triggered by the "#" character. Suggestions are available in the editor and in the **Source Control** view's input box.

## Pull requests

From the **Pull Requests** view you can view, manage, and create pull requests.

### Creating Pull Requests

You can use the **+** button in the **Pull Requests** view to create a pull request. If you have not already pushed your branch to a remote, the extension will do this for you. You can use the last commit message, the branch name, or write a custom title for the pull request. If your repository has a pull request template, this will automatically be used for the description.

### Reviewing

Pull requests can be reviewed from the **Pull Requests** view. You can assign reviewers and labels, add comments, approve, close, and merge all from the pull request description.

From the description page, you can also easily checkout the pull request locally using the **Checkout** button. This will add a new **Changes in Pull Request** view from which you can view diffs of the current changes as well as all commits and the changes within these commits. Files that have been commented on are decorated with a diamond icon. To view the file on disk, you can use the **Open File** inline action.

The diff editors from this view use the local file, so file navigation, IntelliSense, and editing work as normal. You can add comments within the editor on these diffs. Both adding single comments and creating a whole review is supported.

## Issues

### Creating issues

Issues can be created from the **+** button in the **Issues** view. They can also be created using a Code Action for "TODO" comments.

The default issue triggers are:

```json
"githubIssues.createIssueTriggers": [
  "TODO",
  "todo",
  "BUG",
  "FIXME",
  "ISSUE",
  "HACK"
]
```

### Working on issues

From the **Issues** view, you can see your issues and work on them. By default, when you start working on an issue, a branch will be created for you. The commit message input box in the **Source Control** view will be populated with a commit message.
