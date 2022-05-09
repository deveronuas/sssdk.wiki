We follow GitFlow for features and fixes as well as releases. More info here: [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

## Release Process

1. Create a Release Branch `release/1.0`
1. Create a PR `release/1.0` → `main`
1. Merge PR (not squash and merge)
1. Add a Release to that last commit on main branch call it `v1.0`
1. Merge main branch back to develop