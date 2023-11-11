# Code-structure
One of our goals is working in parallel. For achieving this, we want to separate most of the data structure from the UI.
This is done by creating a plugin which handles following points:
- Call the api endpoints
- Catch API errors
- authenticate a user
- fetch data for all endpoints
- implement data model and it's functional abilities
- create state of a users account from all data fetched from the api
- write new data to the api
- provide or act as the interface for all data related functions for the frontend.

From the main package, we can include these functions and use them. This approach enables us to prepare mock data in the plugin and start developing both UI and the backend simultaneous. Another advantage is that we can only export interfaces and not directly interact with the backend logic in the UI which makes it easier for [FFs need to go]