```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'16px'}}}%%
graph TB
    subgraph UI["📱 UI Layer - Jetpack Compose Screens"]
        direction TB
        Profile["Profile Screen"]
        UI_S1[ ]
        SignIn["Sign In Screen"]
        UI_S2[ ]
        Tasks["Tasks Screen"]
        UI_S3[ ]
        CreateTask["Create Task Screen"]
        UI_S4[ ]
        EditTask["Edit Task Screen"]
        UI_S5[ ]
        Meetings["Meetings Screen"]
        UI_S6[ ]
        MeetingDetail["Meeting Detail Screen"]
        UI_S7[ ]
        CreateMeeting["Create Meeting Screen"]
        UI_S8[ ]
        AudioRecording["Audio Recording Screen"]
        UI_S9[ ]
        Ideas["Ideas Screen"]
        UI_S10[ ]
        Overview["Overview Screen"]
        UI_S11[ ]
        ProjectSelection["Project Selection Screen"]
        UI_S12[ ]
        CreateProject["Create Project Screen"]
        UI_S13[ ]
        Camera["Camera Screen"]
    end

    UI ~~~ Space1[ ]

    subgraph Domain["⚙️ Domain Layer - Business Logic"]
        direction TB
        CheckExpired["Check Expired Items"]
        D_S1[ ]
        SuggestTasks["AI Task Assignment"]
        D_S2[ ]
        ValidateInput["Input Validation"]
        D_S3[ ]
        TranscribeAudio["Audio Transcription Logic"]
    end

    Domain ~~~ Space2[ ]

    subgraph Data["💾 Data Layer - Repositories"]
        direction TB
        UserRepo["User Repository"]
        Data_S1[ ]
        TaskRepo["Task Repository"]
        Data_S2[ ]
        ProjectRepo["Project Repository"]
        Data_S3[ ]
        MeetingRepo["Meeting Repository"]
        Data_S4[ ]
        FileRepo["File Storage Repository"]
        Data_S5[ ]
        ChatRepo["Chat Repository"]
        Data_S6[ ]
        InvitationRepo["Invitation Repository"]
        Data_S7[ ]
        TemplateRepo["Task Template Repository"]
        Data_S8[ ]
        ChatbotRepo["Chatbot Repository"]
        Data_S9[ ]
        CameraRepo["Camera Repository"]
    end

    Data ~~~ Space3[ ]

    subgraph Sources["🔌 Data Sources"]
        direction TB
        FireAuth["Firebase Auth"]
        S_S1[ ]
        Firestore[("Firestore Database")]
        S_S2[ ]
        FireStorage[("Firebase Storage")]
        S_S3[ ]
        DeepSeek["DeepSeek API<br/>(REST)"]
        S_S4[ ]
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
    classDef spacer fill:none,stroke:none,color:transparent

    class Profile,Tasks,CreateTask,EditTask,Meetings,MeetingDetail,CreateMeeting,Ideas,Overview,ProjectSelection,CreateProject,Camera,AudioRecording,SignIn uiLayer
    class CheckExpired,SuggestTasks,ValidateInput,TranscribeAudio domainLayer
    class UserRepo,TaskRepo,ProjectRepo,MeetingRepo,FileRepo,ChatRepo,InvitationRepo,TemplateRepo,ChatbotRepo,CameraRepo dataLayer
    class FireAuth,Firestore,FireStorage,DeepSeek,LocalCamera dataSource
    class Space1,Space2,Space3,UI_S1,UI_S2,UI_S3,UI_S4,UI_S5,UI_S6,UI_S7,UI_S8,UI_S9,UI_S10,UI_S11,UI_S12,UI_S13,D_S1,D_S2,D_S3,Data_S1,Data_S2,Data_S3,Data_S4,Data_S5,Data_S6,Data_S7,Data_S8,Data_S9,S_S1,S_S2,S_S3,S_S4 spacer

    linkStyle default stroke:#666,stroke-width:2px
```