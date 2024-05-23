In our project we follow the Monorepo strategy which means that we put everything in the same repository. That's why our root level looks like this:

```
├── .github
├── .gitattributes
├── .gitignore
├── backend
├── frontend
├── MockUps
├── wiki
├── README.md
└── sonar-project.properties
```

| File/Directory              | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| `.github`                   | GitHub-specific configurations, including issue and discussion templates |
| `MockUps`                   | Mockups of the application             |
| `backend`                    | CAP project                                |
| `frontend`                    | Flutter project                  |
| `wiki`                      | Diagrams and images referenced in the project wiki                |
| `sonar-project.properties`  | Configuration file for SonarQube, used for static code analysis            |



## Server-side Structure
```
├── README.md
├── cc-requests
├── db
├── lib
├── node_modules
├── package-lock.json
├── package.json
├── srv
└── tsconfig.json
```
## Client-side Structure

```
├── cashcompass
└── cashcompass_hook
```

### Front-End
```
├── README.md
├── analysis_options.yaml
├── android
├── build
├── cashcompass.code-workspace
├── ios
├── lib
├── linux
├── macos
├── pubspec.lock
├── pubspec.yaml
├── test
├── web
└── windows
```

### FAIL

```
├── CHANGELOG.md
├── LICENSE
├── README.md
├── analysis_options.yaml
├── cashcompass_hook.code-workspace
├── lib
├── pubspec.lock
├── pubspec.yaml
└── test
```