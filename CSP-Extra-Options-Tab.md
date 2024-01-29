# **Features in CSP Extra Options Tab**

Able to change values if you have them in CSP extra options files. The main feature of this tab is its ability to add teleports and portals with ease. It also shows you the file's content and updates it as you change it.

## Reading CSP Extra Options

- **Checking for CSP Extra Options**
  - **Locating CSP File**: The application looks for the csp_extra_options.ini file in the server configuration folder.
  - **Ensuring Necessary Headers**: Checks for the presence of [PORTALS] and [TELEPORT_DESTINATIONS] headers. If these headers are not found, they are added.
  - **Creating Default CSP File**: If the file doesn't exist, a new one is created with a set of default settings, covering various aspects like rules, color customizations, speed limits, and more.

## Loading CSP Extra Options

- **Displaying File Content**: The content of the csp_extra_options.ini file is read and displayed in a text area for easy viewing and editing.

## Managing Teleport Destinations

- **Reading Teleport Points**: Parses the csp_extra_options.ini file to extract teleportation points and their details.
- **Sorting and Displaying Teleport Points**: Extracted teleport points are sorted and displayed in a dropdown menu for selection.
- **Reading Individual Teleport Point Data**: When a specific teleport point is selected, its details (like position and heading) are displayed for review or editing.

## Adding and Managing Teleport Points

### Adding Teleport Points

- **Locating and Analyzing CSP File**: Reads the csp_extra_options.ini file to find existing teleport points.
- **Determining New Point Number**: Calculates the next available point number for a new teleport.
- **Adding New Teleport Point**: Adds a new teleport point with details like position, heading, and group name. If a point with the same position exists, it's updated or noted.
- **Refreshing CSP Options**: After adding, the CSP options are reloaded to reflect the changes.

### Deleting Teleport Points

- **Identifying Point to Delete**: Locates the teleport point based on its position, group name, and heading.
- **Removing Teleport Point**: Deletes the specified teleport point from the CSP file.
- **Updating CSP Options**: Post deletion, the CSP options are refreshed to ensure the changes are applied.

## Adding Portals

- **Locating and Analyzing CSP File**: Reads the csp_extra_options.ini file to find existing Portals.
- **Adding New Portals**: Adds a new portal based on your inputted info.

## Deleting Teleport Portals

- **Identifying Portals to Delete**: Locates the Portal.
- **Removing Portals**: Deletes the specified Portal from the CSP file.
