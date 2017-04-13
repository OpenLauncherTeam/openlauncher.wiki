This class manages the database that stores the desktop and dock. There are three tables for the desktop, dock, and items. The desktop and dock tables only store references to items that are currently shown. The database helper does not check for errors that may arise such as free space, adding a certain item type to another, or widget spanning issues.

The desktop will not be getting information from the database often, only sending updates for individual items. So when an item is added, it will be added to the database and then it will need to be added to the CellContainer directly after, and the same goes for removing or modifying an item.

The addItem() and removeItem() methods will add and remove items from either the desktop or the dock. For actions, apps, and widgets the process is straightforward, but groups have a different action. When a group is added, the database searches the desktop for every item in the group and removes them from view, and the opposite happens when a group is removed.

The desktop and dock can be returned with getDesktop() or getDock() and these methods will return an ArrayList of all of the items visible in the container.