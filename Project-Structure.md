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
| `README.md`         | Provide onboarding steps for the project. | ❌              |
| `tsconfig.json`     | Configuration file for TypeScript compiler options      | ❌              |

## Client-side Structure

```
├── cashcompass
└── cashcompass_hook
```

| File/Directory              | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| `cashcompass`               | Flutter project that contains our application and imports `cashcompass_hook`|
| `cashcompass_hook`          | Reusable Dart package that contains the FAIL.                               |

### Front-End
```
├── android
├── build
├── ios
├── lib
│   ├── controller
│   ├── screens
│   ├── widgets
│   ├── main.dart
│   └── style.dart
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
| `android`                    | Android-specific code and configuration                          | ✅              |
| `build`                      | Directory where build outputs are stored                         | ✅              |
| `ios`                        | iOS-specific code and configuration                              | ✅              |
| `lib`                        | main Dart code                                                   | ❌              |
| `lib/controller`             | Contains controller classes to manage state and logic            | ❌              |
| `lib/screens`                | Screen files representing different UI screens                   | ❌              |
| `lib/widgets`                | Contains reusable UI components                                  | ❌              |
| `lib/main.dart`              | Entry point for the application                                  | ❌              |
| `lib/style.dart`             | Contains style definitions and theme configurations              | ❌              |
| `linux`                      | Linux-specific code and configuration                            | ✅              |
| `macos`                      | macOS-specific code and configuration                            | ✅              |
| `test`                       | Test files                                                       | ❌              |
| `web`                        | Web-specific code and configuration                              | ✅              |
| `windows`                    | Windows-specific code and configuration                          | ✅              |
| `analysis_options.yaml`      | Configuration for Dart analysis options, such as linter rules    | ✅              |
| `cashcompass.code-workspace` | Configuration file for Visual Studio Code workspace settings     | ❌              |
| `pubspec.lock`               | Specifies the exact versions of dependencies used in the project | ✅              |
| `pubspec.yaml`               | Specifies the dependencies and other configuration               | ❌              |
| `README.md`                  | Provides an onboarding steps for the project                     | ❌              |


### FAIL

```
├── lib
│   ├── cashcompass_hook.dart
│   └── src
│       ├── accounts
│       ├── connector
│       ├── currency
│       ├── data_storage
│       ├── intervals
│       └── transactions
├── test
├── analysis_options.yaml
├── cashcompass_hook.code-workspace
├── CHANGELOG.md
├── LICENSE
├── pubspec.yaml
└── README.md
```
| File/Directory                    | Description                                                   | Auto-generated |
| --------------------------------- | ------------------------------------------------------------- | -------------- |
| `lib`                             | Contains the main Dart code and source files                  | ❌              |
| `lib/cashcompass_hook.dart`       | Main entry file for the library                               | ❌              |
| `lib/src`                         | Contains subdirectories for different modules of the library  | ❌              |
| `lib/src/accounts`                | Code related to accounts management                           | ❌              |
| `lib/src/connector`               | Code for connecting different parts of the application        | ❌              |
| `lib/src/currency`                | Code related to currency management                           | ❌              |
| `lib/src/data_storage`            | Code for data storage mechanisms                              | ❌              |
| `lib/src/intervals`               | Code related to handling time intervals                       | ❌              |
| `lib/src/transactions`            | Code related to transaction management                        | ❌              |
| `test`                            | Contains test files                                           | ❌              |
| `analysis_options.yaml`           | Configuration for Dart analysis options, such as linter rules | ❌              |
| `cashcompass_hook.code-workspace` | Configuration file for Visual Studio Code workspace settings  | ❌              |
| `CHANGELOG.md`                    | Provides a log of changes made in each version of the project | ❌              |
| `LICENSE`                         | Contains the license information for the project              | ❌              |
| `pubspec.yaml`                    | Specifies the dependencies and other configuration            | ❌              |
| `README.md`                       | Provides an overview and documentation for the project        | ❌              |