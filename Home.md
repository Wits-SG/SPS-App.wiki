## Description

The Student Support App for the University of Witwatersrand Department of Healthcare and Family Medicine is a mobile application intended to function as a companion app for Medicine students attending Wits. 

## Features

* Rotation Tracking - Connects and uses Wits' Assigned Rotations, all findable in one place.
* Event Tracking - Keep a personal calendar for any events in a student's life.
* Notes - Take short notes to help remember whats happening through a lecture, rotation, tutorial etc.
    * Public notes are available for review, comment and discussion by lecturers and other students.
* Protocols - A list of short instructions and appropriate responses to emergencies students may find themselves in.

## Tech Stack

* Mobile App - Flutter / Dart
* API - Rocket / Rust
* DB - MySQL Community 

## Development Details

1. [Requirements](https://github.com/Wits-SD3-404-Effort-not-Found/SPS-App/wiki/Requirements#requirements)
2. [User Stories](https://github.com/Wits-SD3-404-Effort-not-Found/SPS-App/wiki/Requirements#user-stories)
3. [User Acceptance Tests](https://github.com/Wits-SD3-404-Effort-not-Found/SPS-App/wiki/Requirements#user-acceptance-tests)
4. [Docs](https://github.com/Wits-SD3-404-Effort-not-Found/SPS-App/wiki/Documentation-Overview)
    1. [API](https://github.com/Wits-SD3-404-Effort-not-Found/SPS-App/wiki/API#endpoints)

### App Flow

```mermaid
graph TD

    start[Start]
    finish[End]

    login("Login Page")
    credential_reset("Reset Credentials Page")
    login_type{"Supervisor?"}

    student_calendar("Student Calendar")

    student_notes_home("Student Notes Home")
    student_protocols("Student Protocols")
    student_notes("Student Notes")

    student_comms_home("Student Communication")

    all_settings("Settings")

    supervisor_home("Supervisor Home")
    supervisor_notes("Supervisor Notes")
   
    start --> login
    login <--> credential_reset
    login --> login_type
    login_type -->|No| student
    login_type -->|Yes| supervisor

    subgraph student ["Student Section"]
      student_calendar o--o student_notes_home 
        student_notes_home <--> student_protocols
        student_notes_home <--> student_notes
      student_calendar o--o student_comms_home
    end

    subgraph supervisor ["Supervisor Section"]
      supervisor_home o--o supervisor_notes
    end

    student o-.-o all_settings
    supervisor o-.-o all_settings
    all_settings -->|Logout| finish

```

### Physical View
![Deployment_diagram](https://github.com/Wits-SD3-404-Effort-not-Found/SPS-App/assets/96725360/ad6450fe-ffcf-45db-99cc-d31b192437d0)

### Logical View

```mermaid
erDiagram

Accounts {
  id account_id
  string email
  string hashed_password
  string username
  string cell_number
  binary_string profile_photo
}

Hospitals {
  id hospital_id
  string hospital_name
}

Disciplines {
  id discipline_id
  string discipline_name
}

SessionTokens {
  id session_token_id
  id account_id
  string token
  date expiry_date
}

Notes {
  id note_id
  id account_id
  string note_title
  string note_content
  boolean public
}

Protocols {
  id protocol_id
  string protocol_title
  string protocol_content
}

Events {
  id event_id
  id account_id
  date start_date
  date end_date
  string event_name
  string event_description
}

Rotations {
  id rotation_id
  id event_id
  id hospital_id
  id discipline_id
}

SecurityQuestions {
  id secques_id
  string question
}

SecurityAnswers {
  id secans_id
  id account_id
  id secques_id
  string answer
}

Staff {
  id staff_id
  string first_name
  string last_name
  string email
  string cell_number
}

Accounts ||--o{ SessionTokens : ""
Accounts ||--o{ Notes : ""
Accounts ||--o{ Events : ""
Accounts ||--|{ SecurityAnswers : ""

Events ||--o| Rotations : ""
Hospitals ||--o{ Rotations : ""
Disciplines ||--o{ Rotations : ""

SecurityQuestions ||--o{ SecurityAnswers : ""
```