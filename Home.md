Welcome to the MLib wiki!

The image below shows the core MLib classes and intrfaces that should be used to:
- manage a theme and their resources, and 
- keep track of the currently selected theme.

1) Use the [AppearanceManager](https://github.com/Dirkster99/MLib/blob/master/source/Components/MLib/AppearanceManager.cs) class to create an instance of an object that can track themes and their associated resources.

2) Use an instance of [IThemeInfos](https://github.com/Dirkster99/MLib/blob/master/source/Components/MLib/Interfaces/IThemeInfos.cs) to manage a collections of themes and an [IThemeInfo](https://github.com/Dirkster99/MLib/blob/master/source/Components/MLib/Interfaces/IThemeInfo.cs) instance to manage all resource that are associated to one theme.

Review the demo programs in this repository (eg.: [MDemo](https://github.com/Dirkster99/MLib/blob/34c0a0a9262aa71d95e5184ac65ccc175d95052f/source/MDemo/ViewModels/ThemeViewModel.cs#L39)) to better understand these or create an issue if you have a question.

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/MLib/InterfaceClasses.png)

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/MLib/InterfaceClasses1.png)