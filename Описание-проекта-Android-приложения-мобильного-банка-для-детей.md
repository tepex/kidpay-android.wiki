## [1. Архитектура приложения](#1-Архитектура-приложения)
## [2. Структура проекта](#2-Структура-проекта)
## [3. Рабочий процесс](#3-Рабочий-процесс)
## [4. Полезные ссылки](#4-Полезные-ссылки)
## 1. Архитектура приложения
#### 1.1. В разработке проекта используются подход [Clean Architecture ](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html) и принципы [SOLID](https://ru.wikipedia.org/wiki/SOLID_(%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%BD%D0%BE-%D0%BE%D1%80%D0%B8%D0%B5%D0%BD%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)).
#### 1.2. Взаимодействие с UI осуществляется по [MVP](https://ru.wikipedia.org/wiki/Model-View-Presenter), реализуемому через [Moxy](https://github.com/Arello-Mobile/Moxy).
#### 1.3. Взаимодействие с сервером по протоколу [Apollo GraphQL](https://www.apollographql.com/client)
#### 1.4. [DI](https://ru.wikipedia.org/wiki/%D0%92%D0%BD%D0%B5%D0%B4%D1%80%D0%B5%D0%BD%D0%B8%D0%B5_%D0%B7%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8) реализуется через [Dagger 2](https://google.github.io/dagger/)
#### 1.5. Навигация
Вопрос открыт
#### 1.6. Безопасность
Вопрос открыт

## 2. Структура проекта
#### 2.1. Структура пакетов
``` shell
app
├─ di
├─ presentation
│  ├─ view
│  ├─ presenter
│  └─ model
├─ domain
│  ├─ model
│  └─ interactor (use case)
└─ data
   ├─ network
   ├─ db
   ├─ repositories
   └─ model
```
#### 2.2. Глобальные свойства проекта
- applicationId?
- minSdkVersion = 19 (KitKat)?
- app_name?

## 3. Рабочий процесс
#### 3.1. VCS — [GitHub]()
#### 3.2. CI — [Jenkins]()
#### 3.3. Issue tracking / Project managment — [Jira]()
#### 3.4. Версифицирование
[Семантическое](https://semver.org/lang/ru/).<br>Реализация: [Gradle plugin](https://plugins.gradle.org/plugin/com.gladed.androidgitversion)
#### 3.5. Code Review
#### 3.6. Code Style
[Гугловский](https://google.github.io/styleguide/javaguide.html).
#### 3.7. Логирование
[Simple Logging Facade for Java](https://www.slf4j.org/index.html)<br>
[Для Android](https://www.slf4j.org/android/)
#### 3.8. Документация JavaDoc
Следует вести хотя бы для методов интерфейсов в каждом слое CA.
#### 3.9. Спринты
2 недели
#### 3.10. Выпуск релизов
Процедура выпуска релизов: вопрос открыт.
#### 3.11. Мониторинг, аналитика, PUSH
[Firebase](https://firebase.google.com/)
## 4. Полезные ссылки
- [Классический пример Clean Arch](https://github.com/android10/Android-CleanArchitecture)
- [Еще одна классика от Five](http://five.agency/android-architecture-part-1-every-new-beginning-is-hard/)
- [Android Architecture Book](https://github.com/AndroidArchitecture/AndroidArchitectureBook#%D0%A3%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%81%D1%82%D0%B2%D0%BE-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D1%8F)
- [Руководство по фоновой работе в Android. Часть 4: RxJava](https://habrahabr.ru/company/epam_systems/blog/353852/)
- [Кюветы Android, Часть 1: SDK](https://habrahabr.ru/post/279811/)
- [Погружение в службы Android](https://habrahabr.ru/post/349102/)
- [Dagger 2. Часть первая. Основы, создание графа зависимостей, Scopes](https://habrahabr.ru/post/279125/)
- [Типичные случаи утечки памяти в Java](https://habrahabr.ru/post/132500/) — много годных ссылок по теме в коментах
- [JSR 133 (Java Memory Model) FAQ (перевод)](https://habrahabr.ru/company/golovachcourses/blog/221133/)
