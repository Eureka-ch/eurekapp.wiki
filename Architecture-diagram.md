```mermaid
architecture-beta
    group ui(cloud)[UI Layer]
    group domain(server)[Domain Layer]
    group data(database)[Data Layer]
    group sources(cloud)[Data Sources]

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

    service fireauth(server)[Firebase Auth] in sources
    service firestore(database)[Firestore] in sources
    service firestorage(disk)[Firebase Storage] in sources
    service deepseek(internet)[DeepSeek API] in sources

    profile:L -- R:tasks
    tasks:L -- R:meetings
    meetings:L -- R:ideas
    ideas:L -- R:camera

    validation:L -- R:ailogic

    userrepo:L -- R:taskrepo
    taskrepo:L -- R:meetingrepo
    meetingrepo:L -- R:filerepo
    filerepo:L -- R:chatrepo

    fireauth:L -- R:firestore
    firestore:L -- R:firestorage
    firestorage:L -- R:deepseek

    profile:B -- T:userrepo
    tasks:B -- T:taskrepo
    meetings:B -- T:meetingrepo
    ideas:B -- T:chatrepo
    camera:B -- T:filerepo

    validation:B -- T:taskrepo
    ailogic:B -- T:chatrepo

    userrepo:B -- T:fireauth
    taskrepo:B -- T:firestore
    meetingrepo:B -- T:firestore
    filerepo:B -- T:firestorage
    chatrepo:B -- T:deepseek
```