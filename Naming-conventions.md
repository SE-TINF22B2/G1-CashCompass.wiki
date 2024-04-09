# Git
We follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.4/#summary). It provides an easy set of rules for creating an explicit commit history. For more information, visit the documentation mentioned. We use the tool [Better Commits](https://github.com/Everduin94/better-commits) to make sure everybody aligns to the conventions and to make development easier.

### Branches

When creating branches, we follow the following pattern:

`[your name]/[type]/[issue] [individual name]`

- `type`: What is the purpose of your changes? Currently we are using the following tags
  - feature: for implementing new features
  - fix: for bugfixes
  - hotfix: for urgent fixes such as security vulnerabilities and more important bugs that severely affect the usability of our application
  - refactor: for changes that only improve the source code and have little or no impact on the functionality of the Cash Compass
  - test: for everything concerning testing
  - deployment: for all deployment topics
  - docs: for updating the docs
- `issue`: Enter the number of the issue you are working on.
- `individual name`: This is where you should try to summarize your changes as short and precise as possible. If you need several words, separate them with a dash and write everything in lower case.


### Commits
The commit message should be structured as follows:
``` 
<type>([optional scope]): [issue] <description>

[optional body]

[optional footer]
```
Example: `feat(server): 1 Setup the server`

#### Types
Which area of the application do the changes affect? If none or both apply to your changes, simply leave it out.
- app
- server
- tools
- shared

#### Description of commit
When committing changes, please write your messages according to the following convention:

This commit will `<Your commit message>`.

E.g. `Add naming conventions`


Write the first letter of your message in upper case and the rest in lower case.

### Pull requests

When you open a pull request, remember to label it and link the corresponding issue. Pull requests should always concern only one specific subject. Please use the template and fill in the required information. In the [footer] section of a commit of a branch, you can specify `closes #X` to close an issue automatically if the PR is merged.