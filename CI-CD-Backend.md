!!! Not used anymore. This page is not up to date anymore and is only available for future references.

## Continuous Integration
For CI, there is a GitHub action which runs on every pull requests that is opened. It needs to run successfully before merging is even possible. It performs the following things:
1. Clone the repo and checkout the needed branch
2. Install all dependencies
3. Run the linter
4. Run the tests
5. Build the application 


## Continuous Deployment
Currently our setup is deploying to [render.com](render.com). It also holds our PosgreSQL instance. As our repository is public, the CD GithHub action is fairly easy. It is only triggered on pushes on the main which can just happen throught PRs. When executed, the Webhook of Render is called. Render then pulls the new version, builds all needed things for deployment and serves the API.

#### CD in the future
The preferred setup would be:
1. Building the docker images on GitHub
2. Pushing them to the docker registry
3. Notify the self hosted server about changes
4. Pull the new images and run them
