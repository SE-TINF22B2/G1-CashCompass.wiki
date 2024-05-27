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

| File/Directory | Description                                                              |
| -------------- | ------------------------------------------------------------------------ |
| `.github`      | GitHub-specific configurations, including issue and discussion templates |
| `MockUps`      | Mockups of the application                                               |
| `server`       | CAP project                                                              |
| `client`       | Flutter project                                                          |
| `wiki`         | Diagrams and images referenced in the project wiki                       |



## Server-side Structure
```
├── cc-requests
├── db
├── lib
├── node_modules
├── srv
├── package-lock.json
├── package.json
├── README.md
└── tsconfig.json
```

| File/Directory      | Description                                             | Auto-generated |
| ------------------- | ------------------------------------------------------- | -------------- |
| `cc-requests`       | Requests for the http tool `Bruno`                      | ✅              |
| `db`                | Database models (entity definitions)                    | ❌              |
| `lib`               | Application specific business logic                     | ❌              |
| `node_modules`      | Directory where Node.js packages are installed.         | ✅              |
| `srv`               | Service definitions with HTTP handlers                  | ❌              |
| `package-lock.json` | Specifies the exact versions of Node.js dependencies    | ✅              |
| `package.json`      | Specifies the dependencies and server configurations    | ❌              |
| `README.md`         | Provides an overview and documentation for the project. | ❌              |
| `tsconfig.json`     | Configuration file for TypeScript compiler options      | ❌              |

## Client-side Structure

```
├── cashcompass
└── cashcompass_hook
```

| File/Directory              | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| `cashcompass`               | Flutter project that contains our application and imports cashcompass_hook  |
| `cashcompass_hook`          | Reusable Dart package that contains the FAIL.                               |

### Front-End
```
├── android
├── build
├── ios
├── lib
├── linux
├── macos
├── test
├── web
├── windows
├── analysis_options.yaml
├── cashcompass.code-workspace
├── pubspec.lock
├── pubspec.yaml
└── README.md
```

| File/Directory               | Description                                                      | Auto-generated |
| ---------------------------- | ---------------------------------------------------------------- | -------------- |
| `android`                    | Android-specific code and configuration                          | ✅             |
| `build`                      | Directory where build outputs are stored                         | ✅             |
| `ios`                        | iOS-specific code and configuration                              | ✅             |
| `lib`                        | main Dart code                                                   | ❌             |
| `linux`                      | Linux-specific code and configuration                            | ✅             |
| `macos`                      | macOS-specific code and configuration                            | ✅             |
| `test`                       | Test files                                                       | ❌             |
| `web`                        | Web-specific code and configuration                              | ✅             |
| `windows`                    | Windows-specific code and configuration                          | ✅             |
| `analysis_options.yaml`      | Configuration for Dart analysis options, such as linter rules    | ✅             |
| `cashcompass.code-workspace` | Configuration file for Visual Studio Code workspace settings     | ❌             |
| `pubspec.lock`               | Specifies the exact versions of dependencies used in the project | ✅             |
| `pubspec.yaml`               | Specifies the dependencies and other configuration               | ❌             |
| `README.md`                  | Provides an onboarding steps for the project                     | ❌             |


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