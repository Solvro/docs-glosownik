# Database diagram epxlaining relations between collections

```mermaid
    erDiagram
    VotingSession ||--o{ Admin : "Informacje o prowadzącym głosowanie"
    VotingSession ||--o{ Question : "Referencja"
    Question |o--o| OrderingQuestion : ""
    Question |o--o| MultipleChoiceQuestion : ""
    Question |o--o| OpenQuestion : ""
    MultipleChoiceQuestion ||--|{ QuestionOption : ""
    OrderingQuestion ||--|{ QuestionOption : ""
    VotingSession ||--|| Voters : "Dane o uprawnionych głosujących"
    Voters ||--|| WhitelistVotersList : "Lista e-maili"
    Voters ||--|| DiscordRoleVotersList : "Lista oparta o weryfikacje roli na serwerze Discord"
    VotingSession ||--o{ AuthorizedVoter : "Lista osób uprawnionych do głosowania // REFERENCJA"
    VotingSession ||--o{ Response : "Odpowiedzi uzytkownilkow // REFERENCJA"
    Response |o--o| MultipleChoiceResponse : ""
    Response |o--o| OpenResponse : ""
    Response |o--o| OrderingResponse : ""
    OrderingResponse ||--o{ OrderedValue : ""
    Admin {
        String id PK
        String name
        String surname
        String email
        String password
    }
    VotingSession {
        String id PK
        String adminId FK
        String name
        String description
        Enum status "ACTIVE/SCHEDULED/ARCHIVED"
        int activeQuestionNumber "Przeniesc do question"
        String referenceLink
        Question[] questions "Array of Question"
        Voters votersList "Lista głosujących"
        AuthorizedVoter[] authorizedVoters "Lista zweryfikowanych głosujących"
        Response[] responses "Voters' responses"
        Timestamp startTime ""
        Timestamp endTime ""
    }
    Question {
        String id PK
        String votingSessionId FK
        int number "For questions ordering"
        Enum responsePrivacy "PUBLIC/CONFIDENTIAL"
        Enum type "MultipleChoice/Open/Ordering"
        JSON content "Depends on type of question"
        int timeForVoting "In seconds"
        Timestamp startTime ""
        Timestamp endTime "startTime+timeForVoting"
    }
    MultipleChoiceQuestion {
        String question
        String description
        String imageSource
        int choiceLimit
        QuestionOption[] options
    }
    OrderingQuestion {
        String question
        String description
        String imageSource
        int choiceLimit
        QuestionOption[] options
    }
    QuestionOption {
        int optionNumber
        String value
        String imageSource
    }
    OpenQuestion {
        String question
        String description
        int responseLimit
    }
    Voters {
        Enum type "WHITELIST/DISCORD_ROLE"
        JSON content
    }
    WhitelistVotersList {
        String email
        String verificationCode
    }
    DiscordRoleVotersList {
        String[] allowedRoles
        String serverID "??? pewnie cos takiego bedzie
        potrzebne, trzeba zglebic api dc"
    }
    AuthorizedVoter {
        String id PK "Can be just email,
                    depends on voters list type"
        String votingSessionId FK
        String name
        String surname
        boolean isPresent
        boolean isAuthorized
        boolean isAddedManually
        boolean hasResponded
        String[] repondedQuestionIds "Array of questions' id's that user responded to"
    }
    Response {
        String id PK
        String votingSessionId FK
        String questionId
        String token "Unblinded version, can't be
                        matched with this from GeneratedToken"
        JSON content "Depends on type of question"
    }
    MultipleChoiceResponse {
        String[] values
    }
    OrderingResponse {
        OrderedValue[] valuesOrder
    }
    OrderedValue {
        int order
        String value
    }
    OpenResponse {
        String value
    }

```
