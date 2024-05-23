In our project we follow the Monorepo strategy which means that we put everything in the same repository. That's why our root level looks like this:

```
├── .git
├── .gitattributes
├── .github
├── .gitignore
├── MockUps
├── README.md
├── backend
├── frontend
├── sonar-project.properties
└── wiki
```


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