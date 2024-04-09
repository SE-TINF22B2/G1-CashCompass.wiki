# Technology Decisions
- [Client](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Technologies#choice-of-technology-client)
  - [Native or Cross-Platform](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Technologies#native-or-cross-plattform-app-development)
  - [Which Framework?](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Technologies#which-cross-plattform-language-should-we-use)
  - [Decision: Flutter](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Technologies#decision-flutter)
- [Server](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Technologies#choice-of-technology-server)
  - [Considered Technologies](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Technologies#considered-technologies)
  - [Decision: CAP](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Technologies#decision-cap)

Our project, Cash Compass, consists of two main parts: the server and the mobile clients. The following section describes the technologies we have chosen for the development of the server and client side.

# Choice of technology: Client

As shown in our architectures, we decided to handle most of the logic of the application on the client side. There are several technologies and frameworks available for developing mobile applications, each with its own strengths and considerations. The question now is how to develop the client?

## Native or Cross-Platform App Development 

There are two main ways to develop a mobile application. The first option is to develop the application natively for Android and iOS using the associated programming languages Kotlin and Swift. 
The advantage is that this is the intended development way by the companies which created the operating system. The applications also have high performance, a native look and feel, and the developer has access to the latest native features of the operating system. 
The disadvantage is that if we want the app to run on both Android and iOS, we have to develop two different codebases which takes extra time, especially in small teams.

The other option is cross-platform languages, where the application has the same codebase for Android and iOS. This means that the developers can write code once and run it on different platforms (Android, iOS, Web). This saves a lot of time and makes the development process easier. 

Since Cash Compass should be available to everyone who wants to manage their finances with a single application, we should support both platforms. Due to the limited time and resources (only 5 developers for the whole project) we will use the cross-platform method.

## Which Cross-Plattform Language should we use?

The most popular cross-platform languages are Flutter and React Native. Flutter was developed by Google and React Native was developed by Meta. Both frameworks are very similar in terms of performance and community support. Both support many custom libraries. React Native with the Node package manager and Flutter with the PUB package manager. In terms of features and developer experience, there is not much difference between the two. The biggest differences are in the language used and the way the UI is rendered.

Flutter uses its own programming language, Dart, which is specifically designed and optimised to compile on multiple platforms. It is an object-oriented programming language and similar to Java in terms of syntax and concepts. Flutter renders its UI using a custom rendering engine called Skia. Because the engine renders UI components independently of the native widgets of the underlying platform, it provides a consistent look and feel across different operating systems.

In contrast, React Native uses JavaScript, with react being a required UI library, almost like an extension of the JS language. React Native runs two separate JS threads: one is the main thread that runs the application on whatever native platform it is running on, and the other is a thread that runs the business logic of the application. When React Native renders a component, it is a truly native component on that platform.


## Decision: Flutter

In the end, we decided to use Flutter as the framework to build the mobile application because we liked Flutter's custom rendering method, which allows us to build a complete custom UI in addition to the native components. We also chose Dart over JavaScript because it was specifically designed to build a mobile application and it is object-oriented, which allows us to follow the concept learnt in the previous lectures Programmieren 1/2 and the current lecture OO Best Practices. All in all, the decision was based more on a personal preference of the group than on technical reasons, as both technologies would fit our requirements.

***

# Choice of technology: Server
The decision to select some kind of Node.Js server was quickly made as all of us have experiences in this kind of development and it is by far the most popular one. But because of the popularity, there are tons of different frameworks and technologies that can be used. We finally decided to select CAP, a framework by SAP. Before that, we wanted to use Nest.JS. Functionality and advantages from both can be found below, next to why we decided to switch.

## Considered Technologies
### CAP
The SAP Cloud Application Programming Model (CAP) is a framework of languages, libraries, and tools for building enterprise-grade services and applications. It guides developers along a 'golden path' of proven best practices and a great wealth of out-of-the-box solutions to recurring tasks.

CAP provides a unified development approach, enabling developers to design, build, deploy, and manage applications using a single, cohesive framework. This simplifies the development lifecycle and promotes consistency and standardization across projects, regardless of the underlying technologies or databases.

At the center of CAP lies a model-driven development approach, allowing developers to define data models, business logic, and service definitions using a declarative syntax. This abstraction layer enables rapid prototyping, simplifies complex data structures, and fosters collaboration between developers and domain experts.

CAP accelerates developer productivity through features such as auto-generated APIs, data validation, error handling, and support for asynchronous programming. It also has built-in support for versioning, testing, and continuous integration/continuous deployment (CI/CD).

### Nest.Js
Initially, we wanted to use Nest.js as our backend technology due to its compelling features and architectural advantages. Nest.js stands out for its scalability and maintainability. The framework adopts a modular and scalable architecture inspired by Angular, enabling us to organize our code into reusable modules and components. This approach promotes long-term maintainability.

Moreover, Nest.js is built with TypeScript, offering static typing that enhances developer productivity and code maintainability. With TypeScript, we gain better tooling support, improved error detection, and increased code readability, which are essential for large-scale projects. The framework's dependency injection system further contributes to code modularity and testability, enabling us to write clean, decoupled code that is easier to maintain and test.

Nest.js provides integrated middleware and interceptors, simplifying common tasks such as authentication, logging, and error handling. This reduces boilerplate code and promotes consistency across our codebase.

Furthermore, the vibrant community and ecosystem surrounding Nest.js offer invaluable resources, documentation, and community support. Access to plugins, modules, and community-driven contributions accelerates our development process. The well-structured documentation provided by Nest.js makes it easy for developers to get started and navigate through different features and concepts, further enhancing our development experience.

### Decision: CAP
We started by implementing a mock service with Nest.js. We were impressed by the integrations for automating and simplifying the work. Also the huge community was a big plus, as for almost everything we wanted to do there was some kind of resource or tool already build. But the biggest downside was the amount of boilerplate code to write simple CRUD requests. During that time, we also spent a lot of time on designing our architecture. Due to the fact, that most of the logic is done on the client, our server mainly needed to just take the data and store it in the db, or take data out of the db and serve it to the user. We build a mock service in CAP, and the auto-generated APIs convinced us as almost no boilerplate code needed to be written. But besides this ease for standard requests, also the implementation of custom logic is possible in such a straightforward way, that we finally decided to use CAP instead of Nest.js.