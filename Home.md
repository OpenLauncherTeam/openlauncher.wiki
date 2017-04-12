# Intro

There are three modules.

- launcher - The launcher code

- materialpreffragment - simple library for custom settings pages

- smoothviewpager - modified version of original ViewPager


## launcher

The structure of the launcher is shown below.

### activity
 - Home
 - MinBarEditActivity
 - SettingsActivity
### util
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
### widget
 - AppDrawer
 - [CellContainer](https://github.com/Benny-Kok/OpenLauncher/wiki/CellContainer)
 - [Desktop](https://github.com/Benny-Kok/OpenLauncher/wiki/Desktop)
 - Dock
 - DragOptionView
 - GroupPopupView
 - PageIndicator
 - WidgetView

## materialpreffragment 

A simple library extracted from one of my old projects to enable a custom settings fragment.

## smoothviewpager

A modified version of the original ViewPager with the purpose of achieving similar smooth scrolling to the ViewPager. Even if the user has scrolled very far on the vertical axis scrolling is still enabled.