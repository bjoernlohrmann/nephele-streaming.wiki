This is a first version of coding and style guidelines that we follow in the Stratosphere project.

## Guidelines for Pull Requests / Patches

  - Change in one pull request what you described to change. Do not piggibag other unrelated changes onto the same pull request. Rather, open a second pull request for that. This ensures that pull requests are *topic related*.
  -  Do not reformat spaces/tabs throughout the file, it makes the diffs unreadable and other patches that affect the same files unmergeable. 
  -  Do not use wildcard imports in the core files. They can cause problems when adding to the code and in some cases even during refactoring. The only place where wildcard imports are currently used and accepted are Stratosphere user programs, when importing operators/functions. Tests are a special case of the former.
  - Before the first version of the pull request, rebase onto the latest version of the master branch, clean up your commits, and run ```mvn clean verify``` to make sure that all tests pass.
  - When you get comments on the pull request, asking for changes, leave a separate commit for these changes. *Do not rebase and squash them.* It allows people to review the cleanup work independently. Otherwise reviewers have to go through the entire set of diffs again.
  - Make sure you have Apache License headers in your files. The RAT plugin is checking for that. 


## General Coding Style Guidelines

- No Wildcard imports
- No unused imports
- We are using tabs for indentation, not spaces


### if, while etc.

All statements after `if`, `for`, `while`, `do`, ... must always be encapsulated in a block with curly braces:
```
for (...) {
 ...
}
```

### Comments
Write comments describing your code!
But do not automatically generate comments! (Like these {inherit} whatever comments)

