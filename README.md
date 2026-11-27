# Quiz MERN Master

> Status: Archived — early learning project.

Quiz MERN Master is an archived MERN-style quiz application prototype with authentication and quiz-taking flows. It is preserved as a learning artifact and is not maintained.

## Architecture

```mermaid
flowchart LR
  Browser[React client] --> Auth[Authentication]
  Browser --> Quiz[Quiz screens]
  Quiz --> API[Express API]
  Auth --> API
  API --> Mongo[MongoDB data]
```

## Archived status

No further development is planned. The code reflects an early full-stack learning project and may contain outdated dependencies or patterns. It is retained for portfolio history only.

Built by [Aaron James](https://www.linkedin.com/in/aaron-james-9703a6388/).
