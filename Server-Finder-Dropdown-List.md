# Server Finder Feature

The Server Finder feature allows users to quickly locate and load Assetto Corsa servers from nearby directories. This utility is designed to streamline the process of switching between different server configurations.

## How to Use the Server Finder

1. **Initiate Server Search**: Start by loading a server. The application will begin searching for Assetto Corsa servers in nearby directories, starting from the current server directory.

2. **Browse Found Servers**: The servers found will be listed in a dropdown menu. Each entry represents a different server directory found within two levels of the current server directory.

3. **Select a Server**: Choose the desired server from the dropdown menu. The servers are labeled with their respective directory paths for easy identification.

4. **Load the Selected Server**: After selecting a server from the list, the application will load that particular server’s settings and configurations after pressing the load button.

## Server Finder Logic

- **Directory Traversal**: The application searches up to two directory levels up and down from the current server directory.
- **Server Identification**: Directories containing the `AssettoServer.exe` file are identified as valid server directories.
- **Display and Selection**: Valid server directories are displayed in the dropdown menu, and users can select any of them to load the corresponding server.
- **Exclusion of Current Directory**: The current server directory is excluded from the search results to prevent redundancy.

## Additional Notes

- **Access Limitations**: Some directories might not be accessible due to permission restrictions. These directories are skipped during the search.
- **Threaded Search**: The search operation runs on a separate thread to prevent UI freezing.
- **Immediate Feedback**: As soon as a server directory is found, it is immediately added to the dropdown menu for selection.

## Tips for Users

- **Backup Server Configurations**: It’s recommended to back up your server configurations in case of directory changes or deletions.
---