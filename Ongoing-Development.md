## Keep github-pages up to date
From time to time you should make sure you are using the latest version of Github Pages. On a local branch run 
```
bundle update github-pages
```
Then test everything and commit and push the changes if all is good. 

See [Testing Github Pages Locally](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll#updating-the-github-pages-gem) for more info.

## Dependabot alerts
From time to time, visit the [dependabot alerts](https://github.com/agileopennorthwest/agileopennorthwest.github.io/security/dependabot) page frequently and keep things up to date by merging the PRs there. I like to test locally first:
1. Checkout the branch specified from the PR in a local test branch.
1. Merge from the latest master
1. Run `bundle install`
1. Make sure the site still works. 
1. Discard your local test branch.
1. Merge the PR in github.