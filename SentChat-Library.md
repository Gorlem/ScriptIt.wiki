Key | Type | Description
----|------|------------
`event.message` | `string` | Chat messsage
`event.modify(string message)` | `null` | Modifies the chat message, before it gets get sent to the server
`event.filter()` | `null` | Filters the chat message, so it never gets sent to the server