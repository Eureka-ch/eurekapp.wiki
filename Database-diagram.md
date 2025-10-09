```mermaid
erDiagram
  USERS {
    string uid PK
    string displayName
    string email
    string photoUrl
    timestamp lastActive
  }

  WORKSPACES {
    string workspaceID PK
    string name
    boolean isPersonal
    map members
  }

  GROUPS {
    string groupID PK
    string workspaceId FK
    string name
    map members
  }

  PROJECTS {
    string projectID PK
    string groupId FK
    string name
    string description
    string status
  }

  TASK_TEMPLATES {
    string templateID PK
    string title
    string description
    map definedFields
  }

  TASKS {
    string taskID PK
    string templateId FK
    string projectId FK
    array assignedUserIds
    timestamp dueDate
    timestamp assignedDate
  }

  MEETINGS {
    string meetingID PK
    string contextId FK
    string contextType "WORKSPACE | GROUP | PROJECT | TASK"
    string title
    string status
    map participants
    array attachmentUrls
    array imageUris
  }

  CHAT_CHANNELS {
    string channelID PK
    string name
    string contextId FK
    string contextType "WORKSPACE | GROUP | PROJECT"
  }

  MESSAGES {
    string messageID PK
    string text
    string senderId FK
    timestamp createdAt
    array references
  }

  USERS }o--o{ WORKSPACES : "is member of"
  USERS }o--o{ GROUPS : "is member of"

  WORKSPACES ||--|{ GROUPS : "contains"
  WORKSPACES ||--|{ CHAT_CHANNELS : "hosts"
  WORKSPACES ||--|{ TASK_TEMPLATES : "defines"

  GROUPS ||--|{ PROJECTS : "has"
  GROUPS ||--|{ CHAT_CHANNELS : "hosts"
  GROUPS ||--|{ TASK_TEMPLATES : "defines"

  PROJECTS ||--|{ TASKS : "contains instances of"
  PROJECTS ||--|{ CHAT_CHANNELS : "hosts"
  PROJECTS ||--|{ TASK_TEMPLATES : "defines"

  TASK_TEMPLATES ||--o{ TASKS : "is the template for"

  MESSAGES }o--o{ TASKS : "can reference"
  TASKS }o..o{ MEETINGS : "can be discussed in"
```