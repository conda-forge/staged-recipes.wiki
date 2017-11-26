
These guidelines are not exhaustive, and there are certain to be recipes that require exceptions. When in doubt, ping conda-forge/core on the PR.

- Provide forgiving "reviews;" if a recipe is good enough, just merge it and work the details later. Ideally, open one or more issues on the feedstock to remind everyone to do the clean up.
- Fix it yourself by pushing to the PR branch if you can. In other words, prevent the "block PR due to simple issues"; when reviewing avoid asking for fixes that may block "ready-to-go" PRs; use this helpful rule to decide when to push yourself: "if it takes the same amount of time to comment and do it yourself, just do it yourself". It never hurts to add a short comment on the PR after doing this to thank the contributor for their recipe and explain what you fixed.
- Check to make sure all listed maintainers on a recipe have agreed to be included. Ideally the PR author should note that they have conferred with the individuals that they have listed and have received their approval, or they should ping each individual and have them sign off in a comment on the PR.
- Recipes packaging javascript libraries should follow [these guidlines](https://github.com/conda-forge/staged-recipes/wiki/Recipes-that-bundle-javascript-libraries)
- If there are guidelines that should be added here, please add them!
- Follow the conda-forge code of conduct.
