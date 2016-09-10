# OpenLauncher


***

###Intro

There are three module

- launcher - The launcher code

- materialpreffragment - simple lib for custom settings page

- smoothviewpager - A modified version of original ViewPager


###launcher

The structure goes like this

- activity
 - Home
 - MinBarEditActivity
 - SettingsActivity
- util (Folder)
 - [AppManager](https://github.com/Benny-Kok/OpenLauncher/wiki/AppManager)
 - AppUpdateReceiver
 - DragAction
 - DragNavigationControl
 - GoodDragShadowBuilder
 - GroupIconDrawable
 - IconListAdapter
 - LauncherAction
 - [LauncherSettings](https://github.com/Benny-Kok/OpenLauncher/wiki/LauncherSettings)
 - Tools
 - WidgetHost
- widget (Folder)
 - [AppDrawer](https://github.com/Benny-Kok/OpenLauncher/wiki/AppDrawer)
 - [CellContainer](https://github.com/Benny-Kok/OpenLauncher/wiki/CellContainer)
 - [Desktop](https://github.com/Benny-Kok/OpenLauncher/wiki/Desktop)
 - Dock
 - DragOptionView
 - GroupPopupView
 - PageIndicator
 - WidgetView

###materialpreffragment 

A simple lib extracted from one of my old project, to enable a custom and easy to use settings fragment.

###smoothviewpager

A modified version of original ViewPager in order to achieve the smooth scrolling of the ViewPager. Even if the user has scrolled a lot in the vertical axis, scrolling is still enable.