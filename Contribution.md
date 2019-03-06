# Repository management

No one can push into `master` and `develop` branches.

You can only make pull requests to these branches.

## `master`

Last stable version of the project.

## `develop`

Contains upcoming features.

# Clone repository

```bash
λ git clone https://github.com/Xartrick/boat-tracker.git
```

# How to add a feature?

To add a feature, create a branch based on last version of `develop` branch.

> The name convention is `feature-the_feature_name`.

When you finished you work on this branch, make a PR to `develop` branch and wait for reviews.

After all reviews passed and at least one collaborator approved the PR, someone will merge it into `develop`.

```bash
λ git checkout develop                        # use develop branch
λ git pull                                    # make sure repository is up to date
λ git branch feature-name                     # create a new branch
λ git checkout feature-name                   # use the new branch
# do some commits...
λ git push --set-upstream origin feature-name # push to origin
```

# When do we merge to `master`?

We merge to `master` after a milestone is complete.