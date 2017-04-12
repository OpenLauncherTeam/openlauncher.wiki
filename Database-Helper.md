This class manages the database that stores the desktop and dock. There are three tables for the desktop, dock, and items. The desktop and dock tables only store references to items that are currently shown. The database helper does not check for errors that may arise such as free space, adding a certain item type to another, or widget spanning issues, it only handles what items are currently visible on the desktop and dock.

The addItem() and removeItem() methods will only be used internally to manage individual items, this is mainly important for groups since items will often be shuffled around in groups.

The desktop and dock can be returned with getDesktop() or getDock() and these methods will return an ArrayList of all of the items visible in the container.

The only methods other classes will interact with are addItemDesktop() and removeItemDesktop(), which add and remove items from the two containers. The first parameter is a boolean that specifies whether the item is added to the desktop or the dock, and the second parameter is the item to be added or removed.