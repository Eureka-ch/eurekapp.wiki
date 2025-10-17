```mermaid
architecture-beta
    group ui[UI Layer]
    group domain[Domain Layer]
    group data[Data Layer]
    group sources[Data Sources]
    group firebase[Firebase] in sources

    service profile(mdi:account-circle)[Profile] in ui
    service tasks(mdi:checkbox-marked-circle-outline)[Tasks] in ui
    service meetings(mdi:calendar-account)[Meetings] in ui
    service ideas(mdi:lightbulb-on)[Ideas] in ui
    service camera(mdi:camera)[Camera] in ui

    service validation(mdi:check-decagram)[Validation] in domain
    service ailogic(mdi:brain)[AI Logic] in domain

    service userrepo(mdi:account-box)[User Repo] in data
    service taskrepo(mdi:clipboard-list)[Task Repo] in data
    service meetingrepo(mdi:calendar-clock)[Meeting Repo] in data
    service filerepo(mdi:folder-multiple-image)[File Repo] in data
    service chatrepo(mdi:message-text)[Chat Repo] in data

    service deepseek(mdi:robot)[DeepSeek API] in sources
    service fireauth(logos:firebase)[Firebase Auth] in firebase
    service firestore(logos:firebase)[Firestore] in firebase
    service firestorage(logos:firebase)[Firebase Storage] in firebase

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