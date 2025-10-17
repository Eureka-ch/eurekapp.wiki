```mermaid
architecture-beta
    group ui[UI Layer]
    group domain[Domain Layer]
    group data[Data Layer]
    group sources[Data Sources]
    group firebase[Firebase] in sources

    service profile(server)[Profile] in ui
    service tasks(server)[Tasks] in ui
    service meetings(server)[Meetings] in ui
    service ideas(server)[Ideas] in ui
    service camera(server)[Camera] in ui

    service validation(server)[Validation] in domain
    service ailogic(server)[AI Logic] in domain

    service userrepo(database)[User Repo] in data
    service taskrepo(database)[Task Repo] in data
    service meetingrepo(database)[Meeting Repo] in data
    service filerepo(disk)[File Repo] in data
    service chatrepo(database)[Chat Repo] in data

    service deepseek(internet)[DeepSeek API] in sources
    service fireauth(server)[Firebase Auth] in firebase
    service firestore(database)[Firestore] in firebase
    service firestorage(disk)[Firebase Storage] in firebase

    profile:L -- R:tasks
    tasks:L -- R:meetings
    meetings:L -- R:ideas
    ideas:L -- R:camera

    validation:L -- R:ailogic

    userrepo:L -- R:taskrepo
    taskrepo:L -- R:meetingrepo
    meetingrepo:L -- R:filerepo
    filerepo:L -- R:chatrepo

    deepseek:L -- R:fireauth
    fireauth:L -- R:firestore
    firestore:L -- R:firestorage

    profile:B -- T:userrepo
    camera:B -- T:filerepo
    meetings:B -- T:meetingrepo

    tasks:B -- T:validation
    ideas:B -- T:ailogic

    validation:B -- T:taskrepo
    ailogic:B -- T:chatrepo

    userrepo:B -- T:fireauth
    taskrepo:B -- T:firestore
    meetingrepo:B -- T:firestore
    filerepo:B -- T:firestorage
    chatrepo:B -- T:deepseek
```