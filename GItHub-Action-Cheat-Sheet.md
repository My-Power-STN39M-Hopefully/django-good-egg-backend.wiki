# Rules for Dev
1. Only automate what you must.
2. Only automate what you must!

## Tips

1. **VERY IMPORTANT** most third party actions will run on the branch that the workflow was start at. `git checkout` does **NOTHING** some will allow the branch to be specified but if it isn't assume it runs on the starting branch.
2. Use [Geertvdc/setup-hub](https://github.com/marketplace/actions/setup-hub) to run `hub` commands.
3. Use [actions/checkout@v2](https://github.com/actions/checkout#checkout-v2) to checkout different branches:
```      
- uses: actions/checkout@v2
  with:
  ref: BRANCH
```