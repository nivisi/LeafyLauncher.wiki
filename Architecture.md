> ⚠️ _This page is being written on the go along with the ticket [#213](https://github.com/nivisi/LeafyLauncher/issues/213)_

# Core Libraries

| Component.           | Library |
|:-------------------- |:------- |
| State Management     | [controllable](https://github.com/nivisi/controllable) |
| Dependency Injection | [get_it](https://pub.dev/packages/get_it) + [injectable](https://pub.dev/packages/injectable) |
| Navigation           | [auto_route](https://pub.dev/packages/auto_route) |
| Localization         | _TBD_ |

# Architecture 

The app file is divided in three separate modules:

- Data — contains all the models used in the app;
- Domain — contains services interfaces, their implementation and use cases;
- Presentation — the UI, the platform specific implementations of services, all the controllers, localization etc.

## Data

## Domain

### Use Cases

### Services

## Presentation

## Presentation