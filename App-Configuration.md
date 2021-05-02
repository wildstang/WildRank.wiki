Various settings can be managed from either the `config/config.json` file or the settings page in the web app which is automatically generated from the JSON file.

## Settings
Various app-wide settings.

### Title
The title of the app displayed at the top of every page can be changed.

### Time Format
The format of time used in some pages of the app can be toggled between 12 or 24 hour time.

### Use Images
The use of images across the app can be toggled.

## Defaults
Default values for home page configurations.

## Theme and Dark Theme
All colors across the app can be configured for both light and dark themes.

## Whiteboard
Settings for the whiteboard page. These settings exist for each game year.

### Draw Color
Draw color for non-robot markers.

### Field Width and Height
The expected dimensions of the field background image.

### Magnet Size
The expected height and width of magnets.

### Line Width
The draw width of the markers.

### Robot Magnets
Not available on the web app settings page. Default positions and marker draw color can be changed in each JSON object for each robot position (red and blue 1-3).

### Game Pieces
Not available on the web app settings page. A list of objects representing the name and image location (in `/config`) for each game piece for the game.

## Admins
A comma-separated list of admin user IDs.