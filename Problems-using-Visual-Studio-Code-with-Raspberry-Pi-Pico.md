Known installation issues and solutions:

1) Make sure when you first load VSCode that CMake is not disabled by the user.  If you can't find the CMake extension icon, then this is likely the reason, click on the extensions icon on the left, search for 'CMake' (not CMake Tools) and then click on 'install' if it is not installed or 'enable' if it is currently disabled.

2) When trying to build or debug if you get an error concerning being unable to find the PICO SDK, check:
* Did you start VS Code using the 'Pico Visual Studio Code' start menu item?
* If it says 'no active kit' in the bottom toolbar, click it and select 'Pico ARM GCC'
* Select the CMake extension, at the top are a few icons, click the one that says 'Configure all projects'

