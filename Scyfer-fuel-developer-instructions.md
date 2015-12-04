As this repository is a fork of a repo that is under heavy development, we need a strategy that allows us to keep track of *their* (i.e., mila-udem) changes, but also allows us to maintain our custom features. 

We maintain a branch `mila-udem-master`, which we keep free of all non-accepted features. We can simply pull new changes from the mila-udem/fuel repo to this branch, and merge `mila-udem-master` into `master` when necessary.

When you create a new feature, please proceed as follows:

  1. Update the `mila-udem-master` branch:

      `git checkout mila-udem-master && git pull https://github.com/mila-udem/fuel.git`
  2. Create a feature branch starting from `mila-udem-master`:

      `git checkout -b <feature_branch_name>` 
  3. Implement&test your new feature! Commit often, we can always squash multiple commits to a single one later (if necessary).
  4. If you think your new feature is fuel-worthy, you have 100% coverage, and you comply with the fuel [developer guidelines](http://fuel.readthedocs.org/en/latest/extending_fuel.html), create a pull request. (optional).
  5. Merge your new feature into our `master` branch.

This way, the `master` branch contains all *our* new features, while we can potentially use the feature branches to create PRs that can be merged into mila-udem/fuel without problems.
