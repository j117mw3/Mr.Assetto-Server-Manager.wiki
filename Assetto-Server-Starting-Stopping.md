# Starting and Stopping the Server

The 'Starting and Stopping the Server' feature in your application allows for control and monitoring of an Assetto Corsa server.

## Features

### Starting the Server

- **Server Validation**: Checks if a valid Assetto Corsa server (`AssettoServer.exe`) is present in the selected directory.
- **Server Verification Process**: Executes a test command to ensure server operability and marks it as verified upon success.
- **Starting the Server**: Launches the server as a new process if it's verified and not already running. The UI updates to reflect the server's active status.
- **Output Monitoring**: Captures and displays the server's output stream for runtime monitoring.

### Stopping the Server

- **Server Shutdown**: Terminates the server process and updates the UI to indicate the server has stopped.
- **Server Status Update**: The application updates the server's status to 'not running' after stopping.

### Monitoring Server Status

- **Status Check**: Regularly verifies if `AssettoServer.exe` is operational and updates the server status on the UI.
- **UI Feedback**: Displays the server's current status with color coding for clarity (green for running, yellow for verification needed, red for stopped).

## User Instructions

### How to Start the Server

1. **Initiate Server Start**: Begin by attempting to start the server through the application.
2. **Server Validation**: The application checks for a valid server in the selected directory. If not found, an error message is displayed.
3. **Verification and Launch**: If the server is not verified, the application attempts to verify it. Once verified, or if already running, the server is started.
4. **Monitor Output**: Observe the server's activities via the output stream displayed in the application.

### How to Stop the Server

1. **Initiate Server Stop**: Use the application to stop the running server.
2. **Server Shutdown**: The server is terminated, and the UI reflects this change.
3. **Status Update**: Check the updated server status on the UI.

### Additional Features

- **Updating Server Load Status**: Shows whether a server is currently loaded.

## Usage Tips

- **Regular Server Checks**: Regularly check the server status for operational continuity.
- **Monitor Output for Insights**: Keep an eye on the server's output stream for real-time information and potential issues.
- **Respond to UI Feedback**: Use the color-coded feedback on the UI to understand the server's current state quickly.
---