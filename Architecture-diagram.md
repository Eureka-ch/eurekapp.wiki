```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'16px'}}}%%
graph TB
    subgraph UI["📱 UI Layer - Jetpack Compose Screens"]
        direction TB
        Profile["Profile Screen"]
        Tasks["Tasks Screen"]
        CreateTask["Create Task Screen"]
        EditTask["Edit Task Screen"]

        Meetings["Meetings Screen"]
        MeetingDetail["Meeting Detail Screen"]
        CreateMeeting["Create Meeting Screen"]
        AudioRecording["Audio Recording Screen"]

        Ideas["Ideas Screen"]
        Overview["Overview Screen"]
        ProjectSelection["Project Selection Screen"]
        CreateProject["Create Project Screen"]

        Camera["Camera Screen"]
        SignIn["Sign In Screen"]
    end

    subgraph Domain["⚙️ Domain Layer - Business Logic"]
        direction TB
        CheckExpired["Check Expired Items"]
        SuggestTasks["AI Task Assignment"]
        ValidateInput["Input Validation"]
        TranscribeAudio["Audio Transcription Logic"]
    end

    subgraph Data["💾 Data Layer - Repositories"]
        direction TB
        UserRepo["User Repository"]
        TaskRepo["Task Repository"]
        ProjectRepo["Project Repository"]
        MeetingRepo["Meeting Repository"]

        FileRepo["File Storage Repository"]
        ChatRepo["Chat Repository"]
        InvitationRepo["Invitation Repository"]
        TemplateRepo["Task Template Repository"]

        ChatbotRepo["Chatbot Repository"]
        CameraRepo["Camera Repository"]
    end

    subgraph Sources["🔌 Data Sources"]
        direction TB
        FireAuth["Firebase Auth"]
        Firestore[("Firestore Database")]
        FireStorage[("Firebase Storage")]
        DeepSeek["DeepSeek API<br/>(REST)"]
        LocalCamera["Device Camera"]
    end

    %% UI to Domain connections
    Tasks -.-> CheckExpired
    Tasks -.-> SuggestTasks
    CreateTask -.-> ValidateInput
    EditTask -.-> ValidateInput
    CreateMeeting -.-> TranscribeAudio
    AudioRecording -.-> TranscribeAudio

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
    AudioRecording --> FileRepo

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
    SignIn --> UserRepo

    %% Domain to Data connections
    CheckExpired ==> TaskRepo
    CheckExpired ==> MeetingRepo
    SuggestTasks ==> TaskRepo
    SuggestTasks ==> ProjectRepo
    TranscribeAudio ==> FileRepo
    TranscribeAudio ==> ChatbotRepo

    %% Data Layer to Data Sources
    UserRepo ==> FireAuth
    UserRepo ==> Firestore
    TaskRepo ==> Firestore
    ProjectRepo ==> Firestore
    MeetingRepo ==> Firestore
    FileRepo ==> FireStorage
    ChatRepo ==> Firestore
    InvitationRepo ==> Firestore
    TemplateRepo ==> Firestore
    ChatbotRepo ==> DeepSeek
    CameraRepo ==> LocalCamera

    %% Styling
    classDef uiLayer fill:#E3F2FD,stroke:#1976D2,stroke-width:3px,color:#000
    classDef domainLayer fill:#FFF9C4,stroke:#F57C00,stroke-width:3px,color:#000
    classDef dataLayer fill:#F3E5F5,stroke:#7B1FA2,stroke-width:3px,color:#000
    classDef dataSource fill:#FFEBEE,stroke:#C62828,stroke-width:3px,color:#000

    class Profile,Tasks,CreateTask,EditTask,Meetings,MeetingDetail,CreateMeeting,Ideas,Overview,ProjectSelection,CreateProject,Camera,AudioRecording,SignIn uiLayer
    class CheckExpired,SuggestTasks,ValidateInput,TranscribeAudio domainLayer
    class UserRepo,TaskRepo,ProjectRepo,MeetingRepo,FileRepo,ChatRepo,InvitationRepo,TemplateRepo,ChatbotRepo,CameraRepo dataLayer
    class FireAuth,Firestore,FireStorage,DeepSeek,LocalCamera dataSource

    linkStyle default stroke:#666,stroke-width:2px
```