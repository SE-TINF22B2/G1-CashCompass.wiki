# Git

### Branches

When creating branches, we follow the following pattern:

`[type]/[area]/[individual name]`

- `type`: What is the purpose of your changes? Currently we are using the following tags
  - feature: for implementing new features
  - fix: for bugfixes
  - hotfix: for urgent fixes such as security vulnerabilities and more important bugs that severely affect the usability of our application
  - refactor: for changes that only improve the source code and have little or no impact on the functionality of the Cash Compass
  - test: for everything concerning testing
  - deployment: for all deployment topics
  - docs: for updating the docs
- `area`: Which area of the application do the changes affect? If none or both apply to your changes, simply leave it out.
  - frontend
  - backend
- `individual name`: This is where you should try to summarize your changes as short and precise as possible. If you need several words, separate them with a dash and write everything in lower case.

### Commits

When committing changes, please write your messages according to the following convention:

This commit will `<Your commit message>`.

E.g. `Add naming conventions`


Write the first letter of your message in upper case and the rest in lower case.

### Pull requests

When you open a pull request, remember to label it and link the corresponding issue. Pull requests should always concern only one specific subject. Please use the template and fill in the required information.