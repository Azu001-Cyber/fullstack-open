<!-- New Note Diagram -->

```mermaid
    info
```

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server:GET
    https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML Document
    deactivate server

    browser->server:GET
    https://studies.cs.helsinki.fi/exampleapp/main.css
```