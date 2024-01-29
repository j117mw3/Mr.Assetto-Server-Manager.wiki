### Features in Auto-Install and Car Packs Tab

This tab is for making auto-install easy for your server. It creates the file necessary for auto-installing. If you don't want this function, just press auto-populate cars and auto-populate tracks. This will get your cars from the entry list and present them to the list but blank. From here, you can use the dropdown menu to input the URL link for the download of the car. You can also do this for the track. If you want to add a new track with a custom one that persists, you can add a new track. You can choose your Assetto root folder to get your cars automatically. There will be options then to choose the output folder you want the files to be output to. Note this will make copies, not move. You can create car packs or specified cars.

## Auto-Installation Management

### Creating the Auto-Install File

- **Initial Setup**: Checks if the server folder exists and if not, creates the necessary directories and a default content.json file with a template.
- **Show Auto-Install**: Displays the current content of content.json in a text area, along with a list of cars.

### Managing Car List for Auto-Installation

- **Reading Car List**: Extracts car data from content.json, displaying it in a ComboBox.
- **Loading Selected Car**: When a car is selected, its details (URL, version) are loaded for viewing or editing.

### Saving and Deleting Cars from Auto-Install

- **Saving Car Data**: Updates content.json with new or modified car data (URL, version).
- **Deleting Car Data**: Removes a specific car's data from content.json.

### Managing Track Data for Auto-Install

- **Loading Track Data**: Extracts and displays track information from content.json.
- **Saving Track Data**: Updates content.json with new track information.

## AutoPopulate Track Name

- **Functionality**: Automatically updates the track name in the server's configuration file (content.json) based on the current track path.
- **Process**: Extracts the track name from the given track path and updates the content.json file accordingly.
- **Use Case**: Simplifies the process of updating track information, especially useful when changing tracks frequently.

## AutoPopulate Car Name

- **Functionality**: Automatically populates the car names in the server's auto-install file (content.json) based on the entries in the server's configuration.
- **Process**: Reads unique car names from the server's entry list and updates the content.json file with these car names.
- **Use Case**: Streamlines the process of updating car information for auto-installation, ensuring the server's car list is always up to date.

## DeleteAutoInstall

- **Functionality**: Deletes the existing auto-install file (content.json) and creates a new one.
- **Process**: Checks if content.json exists, deletes it if present, and then creates a new file with a basic template.
- **Use Case**: Useful for resetting the auto-install file to a default state or when starting a new setup.

## Setting Up Assetto Corsa Folders

- **Selecting Root Folder**: Users can choose the Assetto Corsa root directory through a file chooser dialog.
- **Saving and Loading Root Folder Path**: The application remembers the last selected Assetto Corsa root folder for future sessions.

## Managing Zipping Locations

- **Choosing Output Folder for Zipped Files**: Users can specify where they want the zipped files to be saved.
- **Saving and Retrieving Zip Output Path**: Similar to the root folder, the application saves and loads the last used output directory for zipped files.

## Preparing Cars for Zipping

- **Listing Available Cars**: The application scans the server’s configuration files to compile a list of car models. This list is used to determine which cars to package.
- **Zipping Individual Cars**: Users can select a specific car model from the list and package it into a zip file. This process includes progress tracking through a dialog showing the zip operation's progress.
- **Zipping Multiple Cars**: The application also offers a feature to package multiple cars at once. Users can create a car pack with a custom name, and the application will zip all selected cars into a single file.

## Specialized Zipping Tasks

- **Zipping Driver-Specific Cars**: This feature targets cars used by specific drivers. It scans a list of driver names and their associated cars, packaging each car into a zip file.
- **Zipping Traffic Cars**: Similar to driver-specific cars, this feature focuses on cars designated for traffic use in the game. It allows users to create a pack of traffic cars.

## Advanced Zipping Options

- **Separate Zipping for Driver and Traffic Cars**: For more customization, the application can zip each driver's or traffic car into its separate folder, providing individual packages for each car model.
