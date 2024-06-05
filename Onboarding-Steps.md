# Onboarding steps
- [Client - Flutter Project](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Onboarding-Steps#client---flutter-project)
- [Server - CAP Project](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Onboarding-Steps#server---cap-project)

## Client - Flutter Project

### Quick Start
- `git clone https://github.com/SE-TINF22B2/G1-CashCompass.git`
- `cd client/cashcompass`
- `flutter run`

### Setup and Onboarding

#### Flutter
If you haven't installed [Flutter](https://github.com/flutter/flutter) yet, follow these steps:

   - Visit the [Flutter website](https://docs.flutter.dev/get-started/install) and download the SDK for your operating system.
   
   - Extract the downloaded file and place it in the desired installation location

   - Add the Flutter tool to your path:
     - On Windows: 
       ```sh
       set PATH=%PATH%;C:\src\flutter\bin
       ```
     - On macOS and Linux:
       ```sh
       export PATH="$PATH:`pwd`/flutter/bin"
       ```

   - Open a new terminal and run `flutter doctor` to check if you have installed everything correctly
   - Follow any additional setup instructions provided by `flutter doctor`

#### IDE and prerequisites
The recommended IDEs is Visual Studio Code or Android Studio for Flutter development since they both integrate Flutter easily.

- Download VS Code: https://code.visualstudio.com/Download
- Download Android Studio: https://developer.android.com/studio 

For optimal development, install the following extensions for Flutter language support:
https://docs.flutter.dev/tools/vs-code

### Useful links
- [Flutter Repository](https://github.com/flutter/flutter?tab=readme-ov-file)
- [Flutter documentation](https://docs.flutter.dev/)
- [Development wiki](https://github.com/flutter/flutter/wiki)


## Server - CAP Project

### Quick Start
- `git clone https://github.com/SE-TINF22B2/G1-CashCompass.git`
- `cd server`
- `npm run start`

### Setup and Onboarding

#### CAP
If you haven't installed [CAP](https://cap.cloud.sap/docs/about/) and the needed dependencies yet, follow these steps:
- `npm i -g @sap/cds-dk`
- `npm i -g typescript ts-node`

#### IDE and prerequisites
The recommended IDE is Visual Studio Code (or Neovim as your editor :)).

- Download VS Code: https://code.visualstudio.com/Download

For optimal development, install the following extensions for Flutter language support:
https://docs.flutter.dev/tools/vs-code

### Useful links
- [Excellent introduction](https://cap.cloud.sap/docs/get-started/in-a-nutshell)
- [CAP GitHub Org](https://github.com/flutter/flutter?tab=readme-ov-file)
- [CAP documentation](https://cap.cloud.sap/docs/about/)
