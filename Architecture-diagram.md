```mermaid
graph TB
    subgraph "UI Layer"
        Profile[Profile Screen]
        Tasks[Tasks Screen]
        CreateTask[Create Task Screen]
        EditTask[Edit Task Screen]
        Meetings[Meetings Screen]
        MeetingDetail[Meeting Detail Screen]
        CreateMeeting[Create Meeting Screen]
        Ideas[Ideas Screen]
        Overview[Overview Screen]
        ProjectSelection[Project Selection Screen]
        CreateProject[Create Project Screen]
        Camera[Camera Screen]
        AudioRecording[Audio Recording Screen]
        SignIn[Sign In Screen]
    end

    subgraph "Domain Layer (Business Logic)"
        CheckExpired[Check Expired Items]
        SuggestTasks[AI Task Assignment]
        ValidateInput[Input Validation]
        TranscribeAudio[Audio Transcription Logic]
    end

    subgraph "Data Layer - Repositories"
        UserRepo[User Repository]
        TaskRepo[Task Repository]
        ProjectRepo[Project Repository]
        MeetingRepo[Meeting Repository]
        FileRepo[File Storage Repository]
        ChatRepo[Chat Repository]
        InvitationRepo[Invitation Repository]
        TemplateRepo[Task Template Repository]
        ChatbotRepo[Chatbot Repository]
        CameraRepo[Camera Repository]
    end

    subgraph "Data Sources"
        FireAuth[Firebase Auth]
        Firestore[(Firestore Database)]
        FireStorage[(Firebase Storage)]
        DeepSeek[DeepSeek API]
        LocalCamera[Device Camera]
    end

    %% UI to Domain connections
    Tasks --> CheckExpired
    Tasks --> SuggestTasks
    CreateTask --> ValidateInput
    EditTask --> ValidateInput
    CreateMeeting --> TranscribeAudio
    AudioRecording --> TranscribeAudio

    %% UI to Data connections
    Profile --> UserRepo
    Tasks --> TaskRepo
    Tasks --> UserRepo
    CreateTask --> TaskRepo
    CreateTask --> FileRepo
    EditTask --> TaskRepo
    EditTask --> FileRepo
    Meetings --> MeetingRepo
    Meetings --> UserRepo
    MeetingDetail --> MeetingRepo
    MeetingDetail --> FileRepo
    CreateMeeting --> MeetingRepo
    CreateMeeting --> FileRepo
    Ideas --> ChatRepo
    Ideas --> ChatbotRepo
    Overview --> ProjectRepo
    Overview --> TaskRepo
    Overview --> MeetingRepo
    ProjectSelection --> ProjectRepo
    ProjectSelection --> InvitationRepo
    CreateProject --> ProjectRepo
    Camera --> CameraRepo
    Camera --> FileRepo
    AudioRecording --> FileRepo
    SignIn --> UserRepo

    %% Domain to Data connections
    CheckExpired --> TaskRepo
    CheckExpired --> MeetingRepo
    SuggestTasks --> TaskRepo
    SuggestTasks --> ProjectRepo
    TranscribeAudio --> FileRepo
    TranscribeAudio --> ChatbotRepo

    %% Data Layer to Data Sources
    UserRepo --> FireAuth
    UserRepo --> Firestore
    TaskRepo --> Firestore
    ProjectRepo --> Firestore
    MeetingRepo --> Firestore
    FileRepo --> FireStorage
    ChatRepo --> Firestore
    InvitationRepo --> Firestore
    TemplateRepo --> Firestore
    ChatbotRepo --> DeepSeek
    CameraRepo --> LocalCamera

    %% Styling
    classDef uiLayer fill:#d4edda,stroke:#333,stroke-width:2px
    classDef domainLayer fill:#cce5ff,stroke:#333,stroke-width:2px
    classDef dataLayer fill:#fff3cd,stroke:#333,stroke-width:2px
    classDef dataSource fill:#f8d7da,stroke:#333,stroke-width:2px

    class Profile,Tasks,CreateTask,EditTask,Meetings,MeetingDetail,CreateMeeting,Ideas,Overview,ProjectSelection,CreateProject,Camera,AudioRecording,SignIn uiLayer
    class CheckExpired,SuggestTasks,ValidateInput,TranscribeAudio domainLayer
    class UserRepo,TaskRepo,ProjectRepo,MeetingRepo,FileRepo,ChatRepo,InvitationRepo,TemplateRepo,ChatbotRepo,CameraRepo dataLayer
    class FireAuth,Firestore,FireStorage,DeepSeek,LocalCamera dataSource
```