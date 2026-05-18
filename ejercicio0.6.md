# full-stack-open
Ejercicios del curso full stack opende la universidad de helsinki

```mermaid

sequenceDiagram
participant browser
participant server
note right of browser: el usuario hace click en enviar 
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
activate server
server-->>browser: HTML document
deactivate server
note right of browser: en  navegador le hace una peticion al servidor del documento html y este lo regresa con la nueva nota ya ingresada con el estilo 
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
activate server
server-->>browser: files css
deactivate server
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
activate server
server-->>browser: files js
deactivate server
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
activate server
server-->>browser: [{content: "up", date: "2026-05-16T19:59:55.855Z"},…]
deactivate server
note right of browser: js le envia la respuesta ya rederendizada para que el usuario la pueda leer
browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
activate server
server-->>browser: {content: "holu", date: "2026-05-18T01:57:06.763Z"}
deactivate server
```