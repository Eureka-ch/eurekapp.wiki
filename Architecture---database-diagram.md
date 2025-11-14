# Architecture diagram
```mermaid
architecture-beta
      group ui[UI Layer]
      group domain[Domain Layer]
      group data[Data Layer]
      group sources[Data Sources]
      group firebase[Firebase] in sources

      service auth(server)[Authentication] in ui
      service profile(server)[Profile] in ui
      service projects(server)[Projects] in ui
      service tasks(server)[Tasks] in ui
      service meetings(server)[Meetings] in ui
      service ideas(server)[Ideas] in ui
      service camera(server)[Camera] in ui

      service viewmodels(server)[ViewModels] in domain
      service usecases(server)[Use Cases] in domain

      service userrepo(database)[User Repo] in data
      service projectrepo(database)[Project Repo] in data
      service taskrepo(database)[Task Repo] in data
      service meetingrepo(database)[Meeting Repo] in data
      service chatrepo(database)[Chat Repo] in data
      service filerepo(disk)[File Repo] in data
      service inviterepo(database)[Invitation Repo] in data
      service templaterepo(database)[Template Repo] in data
      service speechrepo(server)[STTT Repo] in data

      service fireauth(server)[Firebase Auth] in firebase
      service firestore(database)[Firestore] in firebase
      service firestorage(disk)[Firebase Storage] in firebase
      service cloudfunctions(server)[Cloud Functions] in firebase
      service deepseek(internet)[DeepSeek API] in sources

      auth:L -- R:profile
      profile:L -- R:projects
      projects:L -- R:tasks
      tasks:L -- R:meetings
      meetings:L -- R:ideas
      ideas:L -- R:camera

      viewmodels:L -- R:usecases

      userrepo:L -- R:projectrepo
      projectrepo:L -- R:taskrepo
      taskrepo:L -- R:templaterepo
      templaterepo:L -- R:meetingrepo
      meetingrepo:L -- R:chatrepo
      chatrepo:L -- R:filerepo
      filerepo:L -- R:inviterepo
      inviterepo:L -- R:speechrepo

      fireauth:L -- R:firestore
      firestore:L -- R:firestorage
      firestorage:L -- R:cloudfunctions

      auth:B -- T:userrepo
      profile:B -- T:userrepo
      projects:B -- T:projectrepo
      tasks:B -- T:viewmodels
      meetings:B -- T:meetingrepo
      ideas:B -- T:usecases
      camera:B -- T:filerepo

      viewmodels:B -- T:taskrepo
      viewmodels:B -- T:templaterepo
      usecases:B -- T:chatrepo

      userrepo:B -- T:fireauth
      projectrepo:B -- T:firestore
      taskrepo:B -- T:firestore
      templaterepo:B -- T:firestore
      meetingrepo:B -- T:firestore
      chatrepo:B -- T:deepseek
      filerepo:B -- T:firestorage
      inviterepo:B -- T:firestore
      speechrepo:B -- T:cloudfunctions
```
# Database diagram

## 1. Firestore Database Schema


```mermaid
  erDiagram
        USERS {
            string uid PK
            string displayName
            string email
            string photoUrl
            timestamp lastActive
        }

        PROJECTS {
            string projectId PK
            string name
            string description
            projectstatus status "enum: OPEN, IN_PROGRESS, COMPLETED, ARCHIVED"
            string createdBy FK
            array memberIds "list of user IDs"
        }

        MEMBERS {
            string userId PK,FK
            projectrole role "enum: OWNER, ADMIN, MEMBER"
        }

        CHAT_CHANNELS {
            string channelID PK
            string projectId FK
            string name
            string createdBy FK
        }

        MESSAGES {
            string messageID PK
            string text
            string senderId FK
            timestamp createdAt
            array references "array of entity IDs"
        }

        MEETINGS {
            string meetingID PK
            string projectId FK
            string taskId FK "nullable"
            string title
            meetingstatus status "enum: OPEN_TO_VOTES, SCHEDULED, IN_PROGRESS, COMPLETED"
            int duration "in minutes"
            array meetingProposals "list of MeetingProposal objects"
            timestamp datetime "nullable"
            meetingformat format "enum: IN_PERSON, VIRTUAL, nullable"
            location location "nullable"
            string link "nullable"
            array attachmentUrls
            string audioUrl "nullable"
            string transcriptId FK "nullable"
            string createdBy FK
            array participantIds
        }

        PARTICIPANTS {
            string userId PK,FK
            meetingrole role "enum: HOST, PARTICIPANT"
        }

        TASK_TEMPLATES {
            string templateID PK
            string projectId FK
            string title
            string description
            tasktemplateschema definedFields "custom field schema"
            string createdBy FK
        }

        TASKS {
            string taskID PK
            string templateId FK "nullable"
            string projectId FK
            string title
            string description
            taskstatus status "enum: TODO, IN_PROGRESS, COMPLETED, CANCELLED"
            array assignedUserIds
            timestamp dueDate "nullable"
            timestamp reminderTime "nullable"
            array attachmentUrls
            taskcustomdata customData "template field values"
            string createdBy FK
            array dependingOnTasks "task IDs this depends on"
        }

        INVITATIONS {
            string token PK
            string projectId FK
            boolean isUsed
            string usedBy FK "nullable"
            timestamp usedAt "nullable"
        }

        TRANSCRIPTIONS {
            string transcriptionId PK
            string meetingId FK
            string projectId FK
            string audioDownloadUrl
            string transcriptionText
            transcriptionstatus status "enum: PENDING, PROCESSING, COMPLETED, FAILED"
            string errorMessage "nullable"
            timestamp createdAt
            string createdBy FK
        }

        USERS ||--o{ PROJECTS : "creates"
        USERS ||--o{ CHAT_CHANNELS : "creates"
        USERS ||--o{ MESSAGES : "sends"
        USERS ||--o{ TASK_TEMPLATES : "creates"
        USERS ||--o{ TASKS : "creates"
        USERS ||--o{ MEETINGS : "creates"
        USERS ||--o{ TRANSCRIPTIONS : "creates"

        PROJECTS ||--|{ MEMBERS : "has (subcollection)"
        USERS ||--o{ MEMBERS : "is member via"

        PROJECTS ||--|{ CHAT_CHANNELS : "has (subcollection)"
        CHAT_CHANNELS ||--|{ MESSAGES : "has (subcollection)"

        PROJECTS ||--|{ MEETINGS : "has (subcollection)"
        MEETINGS ||--|{ PARTICIPANTS : "has (subcollection)"
        MEETINGS ||--o{ TRANSCRIPTIONS : "has (subcollection)"
        USERS ||--o{ PARTICIPANTS : "participates via"

        PROJECTS ||--|{ TASK_TEMPLATES : "has (subcollection)"
        PROJECTS ||--|{ TASKS : "has (subcollection)"

        TASK_TEMPLATES ||--o{ TASKS : "is template for"
        MEETINGS }o--o| TASKS : "can reference (taskId)"
        MESSAGES }o--o{ TASKS : "can reference via references array"
        USERS }o--o{ TASKS : "assigned to (assignedUserIds)"
        TASKS }o--o{ TASKS : "depends on (dependingOnTasks)"

        INVITATIONS }o--|| PROJECTS : "invites to"
        INVITATIONS }o--o| USERS : "used by"
```

## 2. Firebase Storage Structure

```mermaid
graph TB
        ROOT[Firebase Storage Root]

        ROOT --> PROFILE_PHOTOS[profilePhotos/]
        ROOT --> USERS_DIR[users/]
        ROOT --> PROJECTS_DIR[projects/]

        PROFILE_PHOTOS --> PROFILE_FILE["userId.ext<br/>Profile photos<br/>Public read, owner write only"]

        USERS_DIR --> USER_ID["userId/"]
        USER_ID --> USER_FILES["filename<br/>Personal files<br/>e.g., documents"]

        PROJECTS_DIR --> PROJECT_ID["projectId/"]

        PROJECT_ID --> PROJECT_FILES["filename<br/>Project-level files<br/>e.g., project documentation"]
        PROJECT_ID --> TASKS_DIR[tasks/]
        PROJECT_ID --> MEETINGS_DIR[meetings/]

        TASKS_DIR --> TASK_ID["taskId/"]
        TASK_ID --> TASK_ATTACHMENTS_DIR[attachments/]
        TASK_ATTACHMENTS_DIR --> TASK_FILES["filename<br/>Task attachments<br/>e.g., requirements, designs"]

        MEETINGS_DIR --> MEETING_ID["meetingId/"]
        MEETING_ID --> MEETING_ATTACHMENTS_DIR[attachments/]
        MEETING_ID --> MEETING_TRANSCRIPTIONS_DIR[transcriptions/]
        MEETING_ATTACHMENTS_DIR --> MEETING_ATTACH_FILES["filename<br/>Meeting attachments<br/>e.g., slides, notes"]
        MEETING_TRANSCRIPTIONS_DIR --> MEETING_TRANS_FILES["filename<br/>Audio transcriptions<br/>e.g., recording.mp3"]

        style ROOT fill:#e1f5ff
        style PROFILE_PHOTOS fill:#fff4e6
        style USERS_DIR fill:#fff4e6
        style PROJECTS_DIR fill:#fff4e6
        style PROFILE_FILE fill:#d4edda
        style USER_FILES fill:#d4edda
        style PROJECT_FILES fill:#d4edda
        style TASK_FILES fill:#d4edda
        style MEETING_ATTACH_FILES fill:#d4edda
        style MEETING_TRANS_FILES fill:#d4edda
```
