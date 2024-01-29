## Starting the Server

- **Server Validation**: Before starting, the application verifies that a valid Assetto Corsa server (AssettoServer.exe) is present in the selected directory.
- **Server Verification Process**: Runs a test command on the server to ensure it's operational. If successful, the server is marked as verified.
- **Starting the Server**: If the server is verified and not already running, it's launched as a new process. This action is accompanied by a UI update to indicate that the server is active.
- **Output Monitoring**: Captures and displays the server's output stream in a text area, allowing users to monitor the server's runtime activities.

## Stopping the Server

- **Server Shutdown**: The server process is terminated, and the UI is updated to reflect that the server has stopped.
- **Server Status Update**: After stopping the server, the application updates its status to indicate it's no longer running.

## Monitoring Server Status

- **Status Check**: Regularly checks if the AssettoServer.exe process is running and updates the server status on the UI.
- **UI Feedback**: The server's current status (running, not running, or verification needed) is displayed on a button, with color coding for quick recognition (green for running, yellow for not running, red for stopped).

## Server Load Status

### Updating Server Load Status

- **Displaying Server Status**: Updates a label on the interface to indicate whether a server is currently loaded or not. This status depends on whether the user has successfully chosen a server.

### Updating Track Information

- **Reading Server Configuration**: Reads the server configuration file and extracts track-related information, such as the current track and its configuration.
