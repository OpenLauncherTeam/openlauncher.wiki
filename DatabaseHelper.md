This class manages the database that stores the desktop and dock. The database helper does not check for errors that may arise such as free space, adding a certain item type to another, or widget spanning issues.

The desktop will not be sending or receiving bulk information from the database often, only sending updates for individual items. When an item is added, it will be created in the database and then it will need to be added to a [CellContainer](https://github.com/Benny-Kok/OpenLauncher/wiki/CellContainer) directly after, the same goes for updating or removing an item.

The desktop and dock can be returned with getDesktop() or getDock() and these methods will return an ArrayList of all of the items visible in the container.