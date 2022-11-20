
## Dependabot alerts
Visit the [dependabot alerts](https://github.com/agileopennorthwest/agileopennorthwest.github.io/security/dependabot) page frequently and keep things up to date by merging the PRs there. I like to test locally first:
1. Checkout the branch specified from the PR in a local test branch.
1. Merge from the latest master
1. Run `bundle install`
1. Make sure the site still works. 
1. Discard your local test branch.
1. Merge the PR in github.