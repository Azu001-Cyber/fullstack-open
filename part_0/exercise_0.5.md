<!-- Single page app diagram -->


```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server:GET
    https://studies.cs.helsinki.fi/exampleapp/spa.
    activate server
    server-->>browser:HTML Document
    deactivate server

    browser->>server:GET
    https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser:main.css
    deactivate server
```