# TV-Browser Trakt Plugin

The purpose of the plugin is to integrate functions of Trakt.tv into TV-Browser.

## Functions

The only function the plugin currently provides is to set programs that you have already watched to the lowest importance.

## Usage

After installing the plugin, open the settings for it and login with your Trakt account. After that use the Synchronize menu item from the Trakt Tools menu. This will download the history of movies and episodes you have watched. Every time you click on the button afterwards the plugin will get the new items that have been added to the history since the last synchronization.

The plugin will then try to find programs in your history using the title of the movie or the show and episode title. If an entry is found then the importance for the program will be set to the minimum. You can see details about the history and a link to the Trakt page in the program information dialog for these programs.

Unfortunately not all program titles match the titles used on Trakt. If you find a movie or episode that is not detected even if you watched it, then you can use 'Assign ... from Trakt' from the context menu of the program. This will perform a search on Trakt. If the correct movie or episode is found you can select it and assign it to the program. The plugin will remember this decision and will find the movie or episode in the future if it is using the same name. If it is not found you can try a different search term from the combo box or enter something entirely different yourself.