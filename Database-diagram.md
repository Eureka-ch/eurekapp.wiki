# 1. Firestore Database Schema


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
          string status "enum: OPEN, CLOSED, ARCHIVED"
          string createdBy FK
          array memberIds "list of user IDs"
          timestamp createdAt
      }

      MEMBERS {
          string userId PK,FK
          string role "enum: OWNER, ADMIN, MEMBER"
      }

      CHAT_CHANNELS {
          string channelId PK
          string name
          string description
          string createdBy FK
          timestamp createdAt
      }

      MESSAGES {
          string messageId PK
          string text
          string senderId FK
          timestamp createdAt
          array references "array of document references"
      }

      MEETINGS {
          string meetingId PK
          string projectId SK
          string taskId SK "nullable"
          string title
          meetingstatus status "enum: OPEN_TO_VOTES, SCHEDULED, IN_PROGRESS, COMPLETED"
          timeslot timeslot
          array meetingdatetimevotes datetimevotes
          array meetingformatvote formatvotes
          timestamp datetime
          meetingformat format "enum: IN_PERSON, VIRTUAL"
          location location "nullable"
          string link "nullable"
          array string attachmenturls
          string createdby
          array string participantids
         
      }

      PARTICIPANTS {
          string userId PK,FK
          string role "enum: HOST, PARTICIPANT"
      }

      TASK_TEMPLATES {
          string templateId PK
          string title
          string description
          map definedFields "custom field definitions"
          string createdBy FK
          timestamp createdAt
      }

      TASKS {
          string taskId PK
          string templateId FK "nullable"
          string title
          string description
          string status "enum: TODO, IN_PROGRESS, DONE, CANCELLED"
          array assignedUserIds
          timestamp dueDate
          map customFields "values for template fields"
          string createdBy FK
          timestamp createdAt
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

# 2. Firebase Storage Structure

```mermaid
graph TB
      ROOT[Firebase Storage Root]

      ROOT --> USERS_DIR[users/]
      ROOT --> PROJECTS_DIR[projects/]

      USERS_DIR --> USER_ID["userId/"]
      USER_ID --> USER_FILES["filename<br/>Personal files<br/>e.g., profile photos, documents"]

      PROJECTS_DIR --> PROJECT_ID["projectId/"]

      PROJECT_ID --> PROJECT_FILES["filename<br/>Project-level files<br/>e.g., project documentation"]
      PROJECT_ID --> TASKS_DIR[tasks/]
      PROJECT_ID --> MEETINGS_DIR[meetings/]

      TASKS_DIR --> TASK_ID["taskId/"]
      TASK_ID --> TASK_FILES["filename<br/>Task attachments<br/>e.g., requirements, designs"]

      MEETINGS_DIR --> MEETING_ID["meetingId/"]
      MEETING_ID --> MEETING_FILES["filename<br/>Meeting attachments<br/>e.g., slides, recordings"]

      style ROOT fill:#e1f5ff
      style USERS_DIR fill:#fff4e6
      style PROJECTS_DIR fill:#fff4e6
      style USER_FILES fill:#d4edda
      style PROJECT_FILES fill:#d4edda
      style TASK_FILES fill:#d4edda
      style MEETING_FILES fill:#d4edda
```
