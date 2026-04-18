# h1

### create practitioner

```Mermaid
sequenceDiagram
participant C as client
participant A as account_service
participant F as firebase
participant FH as fhir

C->>A: create account (name, email...)
A->>F: create user (name, email...)
F->>A: FirebaseRecord(new)
A->>FH: create practitioner(firebaserecord id)
```

  

Do other Copilot features, such as regular code generation, work for you?

  

The multitude of tables and numerous date/timestamp columns make it challenging for analysts to identify the root cause through simple observation. It would be more beneficial to have the payload received by the caller.