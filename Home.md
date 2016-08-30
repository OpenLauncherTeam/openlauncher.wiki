# OpenLauncher


***

Waring : This is not up-to-date, I will update it soon
###Intro

There are three module

- app - The launcher code

- smoothviewpager - A modified version of original ViewPager

- viewpagerindicator - A modified version of original [ViewPagerIndicator](https://github.com/JakeWharton/ViewPagerIndicator)


###app

The structure goes like this

- util (Folder)
 - [AppManager](https://github.com/Benny-Kok/OpenLauncher/wiki/AppManager)
 - DragAction
 - [LauncherSettings](https://github.com/Benny-Kok/OpenLauncher/wiki/LauncherSettings)
 - Tools
- widget (Folder)
 - [AppDrawer](https://github.com/Benny-Kok/OpenLauncher/wiki/AppDrawer)
 - [CellContainer](https://github.com/Benny-Kok/OpenLauncher/wiki/CellContainer)
 - [Desktop](https://github.com/Benny-Kok/OpenLauncher/wiki/Desktop)
 - Dock
- Home


###smoothviewpager

A modified version of original ViewPager in order to achieve the smooth scrolling of the ViewPager. Even if the user has scrolled a lot in the vertical axis, scrolling is still enable.

###viewpagerindicator

A modified version of original [ViewPagerIndicator](https://github.com/JakeWharton/ViewPagerIndicator), because it only works with the default ViewPager, so I had to change the ViewPager usage to SmoothViewPager.