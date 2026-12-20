# Exercise 0.6 - New Note in Single Page App Diagram

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a new note and clicks Save

    Note right of browser: JavaScript prevents the default form submission

    Note right of browser: Browser creates a new note object containing content and date

    Note right of browser: Browser adds the new note to the local notes array

    Note right of browser: Browser clears the input field

    Note right of browser: Browser executes redrawNotes() to update the displayed notes

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server

    Note left of server: Server receives the new note in JSON format

    Note left of server: Server stores the new note

    server-->>browser: HTTP 201 Created
    deactivate server

    Note right of browser: Browser remains on the same page without reloading
```
