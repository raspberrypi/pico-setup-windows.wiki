## Known installation issues and solutions:

1. Make sure when you first load Visual Studio Code that the CMake extension is not disabled by the user.  If you can't find the CMake extension icon, then this is likely the reason, click on the _Extensions_ icon on the left sidebar, search for 'CMake' (not CMake Tools) and then click on 'install' if it is not installed or 'enable' if it is currently disabled.

1. When trying to build or debug if you get an error concerning being unable to find the PICO SDK, check:
   - Did you start VS Code using the 'Pico Visual Studio Code' start menu item?
   - If it says 'no active kit' in the bottom toolbar, click it and select 'Pico ARM GCC'
   - Select the CMake extension, at the top are a few icons, click the one that says 'Configure all projects'

1. Make sure you have the recommended configuration files in your project's `.vscode` folder. These can be copied from the pico-examples repository that is copied by the installer.
   - Alternatively, if you opted not to copy the examples, you can copy all of [the JSON files here](https://github.com/raspberrypi/pico-setup-windows/tree/master/packages/pico-examples/ide/vscode) into your project `.vscode` folder.

1. If the installer shows you a message saying that Visual Studio Code could not be installed, please download and install it manually from [code.visualstudio.com](https://code.visualstudio.com/).
   - When you open the pico-examples project copied by the installer, you will be prompted to install the recommended extensions. Install these extensions for the full functionality of the SDK. If you do not see the recommended extensions message, click _Extensions_ on the sidebar and look in the _Recommended_ section.

1. If you see messages about being unable to find compilation information, or a build not working after changing the build type or adding/removing files, please try reconfiguring the CMake project:
   - Click _CMake_ on the sidebar.
   - Click the ellipsis button at the top where it says _CMake: Project Outline_.
   - Click _Clean Reconfigure All Projects_.
   - Alternatively, press `Ctrl+Shift+P` to bring up the command palette, start typing "reconfigure", and choose the _CMake: Delete Cache and Reconfigure_ command.
   - You can also delete the `build` sub-folder entirely to re-create it from scratch.