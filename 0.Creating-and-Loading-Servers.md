## Creating a Server

- **Download Server Zip File**: Connects to a URL (GitHub link) and downloads a zip file containing the server.
- **Save to Temporary File**: Saves the downloaded server zip file to a temporary file, which will be deleted upon exit.
- **Progress Tracking**: Tracks the download progress, although the progress variable is not currently used to update any UI component.
- **Choose Server Directory and Name**: Lets the user choose a directory for the server. Then prompts for a server name.
- **Create Server Directory**: Creates a new directory for the server based on the user's choice and server name.
- **Create Presets Folder**: Checks if a "presets" folder exists in the new server directory. If not, it creates one.
- **Extract Server Files**: Extracts the contents of the server zip file into the new server directory.
- **Choose Packed Server Zip File**: Lets the user choose a packed server zip file.
- **Extract Packed Server Files**: Extracts the contents of the packed server zip file into the new server directory.
- **Load Configuration Files**: Assigns paths for server_cfg.ini, entry_list.ini, and extra_cfg.yml for further configuration and use.
- **Server Verification and Start**: Marks the server as verified, starts the server, then resets the verification flag after a brief pause.
- **Error Handling**: Catches and handles exceptions, displaying error messages.

## Loading an Existing Server

- **Choosing an Existing Server**: Users can select an existing server folder using a file chooser. The application remembers the last used folder for convenience.
- **Verifying Server Files**: Checks for the presence of essential configuration files in the chosen server folder. If files are missing, the user is notified, and the process is halted.
- **Loading Server Configurations**: Once a valid server folder is chosen and verified, the application loads the server's configuration settings for further management or editing.

## Server Finder

### Finding Nearby Server

- **Functionality**: This feature finds Assetto Corsa servers in the vicinity of the currently selected server directory.
- **Server Detection**: Searches up to two directory levels up and down from the current server directory and lists any discovered Assetto Corsa servers.
- **Display and Selection**: Detected servers are displayed in a combo box, allowing users to select and load different servers.

### Loading a Selected Server

- **Server Selection**: When a user selects a server from the combo box, the application loads the configuration of that server using the load button to the right of it.
