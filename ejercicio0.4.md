# full-stack-open
Ejercicios del curso full stack opende la universidad de helsinki

```mermaid

sequenceDiagram
participant browser
participant server
note right of browser: el navegador recupera el codigo html y su estructura
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
activate server
server-->>browser: HTML document
deactivate server
note right of browser: el archivo html manda por un post la newnota a js y recupera asu vez el archivo js y css
browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
activate server
server-->>browser: note holA
deactivate server
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
activate server
server-->>browser: files js
deactivate server
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
activate server
server-->>browser: files css
deactivate server
note right of browser: el js comienza a ejecutarse y envia las notas mediante un archivo json sin procesar y al llegar se ejecuta un controlador de eventos que las muestra mediante un DOM Api
browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
activate server
server-->>browser: [{content: "hhrr", date: "2026-05-16T18:02:38.574Z"},…]
deactivate server
```

