## Check the changes to be committed:

```bash
git status
```

This command will show all files that were changed, deleted or created

## Adding changes

In order to add the changes you should run the following in the project root:

```bash
git add .
```

## Commit changes

Once you added all files needed you can run:

```bash
git commit -m "<type>: <description>"
```

Replace `<type>` by:

- `feature` – a new feature is introduced with the changes
- `fix` – a bug fix has occurred
- `chore` – changes that do not relate to a fix or feature and don't modify src or test files (for example updating dependencies)
- `refactor` – refactored code that neither fixes a bug nor adds a feature
- `documentation` – updates to documentation such as a the README or other markdown files
- `style` – changes that do not affect the meaning of the code, likely related to code formatting such as white-space, missing semi-colons, and so on.
- `test` – including new or correcting previous tests
- `performance` – performance improvements
- `ci` – continuous integration related
- `build` – changes that affect the build system or external dependencies
- `revert` – reverts a previous commit

And `<description>` by any message that describes the work done.

E.g.: git commit -m "feature: Add player routes"

## Push changes to GitHub (Send)

After adding the files and creating a commit, you'll need to send the files to git using:

```bash
git push origin <your-branch-name>
```

E.g.:  git push origin pr-backend-config-daniel


## Create a Pull Request

Now go to the git repository, then Pull Requests, find your branch and click to create a new pull request.

**NOTE:** Please fill in all the information asked on the PR description