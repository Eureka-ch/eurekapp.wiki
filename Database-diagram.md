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
      map members
    }

    CHAT_CHANNELS {
      string channelID PK
      string projectId FK
      string name
    }

    MESSAGES {
      string messageID PK
      string channelId FK
      string text
      string senderId FK
      timestamp createdAt
      array references
    }

    MEETINGS {
      string meetingID PK
      string projectId FK
      string taskId FK "nullable, to be used when meeting concerns a task"
      string title
      string status
      map participants
      array attachmentUrls
      array imageUris
    }

    TASK_TEMPLATES {
      string templateID PK
      string projectId FK
      string title
      string description
      map definedFields
    }

    TASKS {
      string taskID PK
      string projectId FK
      string templateId FK
      array assignedUserIds
      timestamp dueDate
      timestamp assignedDate
    }

    USERS }o--o{ PROJECTS : "is member of"

    PROJECTS ||--|{ CHAT_CHANNELS : "hosts"
    PROJECTS ||--|{ MEETINGS : "hosts"
    PROJECTS ||--|{ TASK_TEMPLATES : "defines"
    PROJECTS ||--|{ TASKS : "contains"

    CHAT_CHANNELS ||--|{ MESSAGES : "contains"
    
    TASK_TEMPLATES ||--o{ TASKS : "is template for"

    USERS }o--o{ MESSAGES : "sends"
    USERS }o--o{ TASKS : "assigned to"
    USERS }o--o{ MEETINGS : "participates in"

    MEETINGS }o--o| TASKS : "can be about
  (taskId)"
    MESSAGES }o--o{ TASKS : "can reference"
```