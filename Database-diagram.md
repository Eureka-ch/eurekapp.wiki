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
        string status
        string createdBy FK
      }

      MEMBERS {
        string userId PK,FK
        string role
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
        array references
      }

      MEETINGS {
        string meetingID PK
        string projectId FK
        string taskId FK "nullable"
        string title
        string status
        array attachmentUrls
        string createdBy FK
      }

      PARTICIPANTS {
        string userId PK,FK
        string role
      }

      TASK_TEMPLATES {
        string templateID PK
        string projectId FK
        string title
        string description
        map definedFields
        string createdBy FK
      }

      TASKS {
        string taskID PK
        string templateId FK
        string projectId FK
        array assignedUserIds
        timestamp dueDate
        string createdBy FK
      }

      USERS ||--o{ PROJECTS : "creates"
      USERS ||--o{ CHAT_CHANNELS : "creates"
      USERS ||--o{ MESSAGES : "sends"
      USERS ||--o{ TASK_TEMPLATES : "creates"
      USERS ||--o{ TASKS : "creates"
      USERS ||--o{ MEETINGS : "creates"

      PROJECTS ||--|{ MEMBERS : "has (subcollection)"
      USERS ||--o{ MEMBERS : "is member via"

      PROJECTS ||--|{ CHAT_CHANNELS : "has (subcollection)"
      CHAT_CHANNELS ||--|{ MESSAGES : "has (subcollection)"

      PROJECTS ||--|{ MEETINGS : "has (subcollection)"
      MEETINGS ||--|{ PARTICIPANTS : "has (subcollection)"
      USERS ||--o{ PARTICIPANTS : "participates via"

      PROJECTS ||--|{ TASK_TEMPLATES : "has (subcollection)"
      PROJECTS ||--|{ TASKS : "has (subcollection)"

      TASK_TEMPLATES ||--o{ TASKS : "is template for"
      MEETINGS }o--o| TASKS : "can reference (taskId)"
      MESSAGES }o--o{ TASKS : "can reference (references array)"
      USERS }o--o{ TASKS : "assigned to (assignedUserIds array)"
```