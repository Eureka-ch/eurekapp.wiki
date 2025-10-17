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
    service filerepo(database)[File Repo] in data
    service chatrepo(database)[Chat Repo] in data

    service fireauth(server)[Firebase Auth] in firebase
    service firestore(database)[Firestore] in firebase
    service firestorage(disk)[Firebase Storage] in firebase
    service deepseek(internet)[DeepSeek API] in sources

    tasks:B -- T:taskrepo
    meetings:B -- T:meetingrepo
    ideas:B -- T:chatrepo
    camera:B -- T:filerepo
    profile:B -- T:userrepo

    validation:B -- T:taskrepo
    ailogic:B -- T:chatrepo

    userrepo{data}:B -- T:fireauth{firebase}
    taskrepo{data}:B -- T:firestore{firebase}
    meetingrepo{data}:B -- T:firestore{firebase}
    filerepo{data}:B -- T:firestorage{firebase}
    chatrepo:B -- T:deepseek
```