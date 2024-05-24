In our project we follow the Monorepo strategy which means that we put everything in the same repository. That's why our root level looks like this:

```
├── .github
├── .gitattributes
├── .gitignore
├── server
├── client
├── MockUps
├── wiki
└── README.md
```

| File/Directory              | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| `.github`                   | GitHub-specific configurations, including issue and discussion templates |
| `MockUps`                   | Mockups of the application             |
| `server`                    | CAP project                                |
| `client`                    | Flutter project                  |
| `wiki`                      | Diagrams and images referenced in the project wiki                |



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

| File/Directory              | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| `cc-requests`               | Requests for the http tool `Bruno` (generated) |
| `db`                        | Database models (entity definitions) |
| `lib`                       | Application specific business logic | 
| `package.json`              | Server Configuration and dependencies |
| `srv`                       | Service definitions with http handlers |
| `tsconfig.json`             | TypeScript configuration |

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