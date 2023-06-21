# FAQ and Troubleshooting

## Using Visual Studio Code

### How do I set the PICO_BOARD?
In your `.vscode\settings.json`, add the `PICO_BOARD` variable to the `"cmake.configureSettings"` hashtable. You can also add more settings for configuring the Pico SDK and your project there, like this:
```jsonc
{
  // ...
  "cmake.configureSettings": {
    "CMAKE_MODULE_PATH": "${env:PICO_INSTALL_PATH}/pico-sdk-tools",
    "PICO_BOARD": "pico_w",
    "WIFI_SSID": "xxx",
    "WIFI_PASSWORD": "xxx"
  },
  // ...
}
```

### How can I change between Debug and Release builds?
Click the _CMake: [Debug]_ status bar item at the bottom of the window.

### I missed the prompt to select a kit - how do I configure and build the project?
Use the command palette (`Ctrl+Shift+P`) and select the _CMake: Configure_ command, then select _CMake: Build Target_ or _CMake: Build_ (to build all targets).

### How can I run OpenOCD outside Visual Studio Code, and have the debugger connect to it?
Assuming that you have a properly flashed and connected Picoprobe ([see the tutorial](https://github.com/raspberrypi/pico-setup-windows/blob/master/docs/tutorial.md)), and have the [configuration files](https://github.com/raspberrypi/pico-setup-windows/tree/master/packages/pico-examples/ide/vscode) included with the installer copied to your project:
1. Open VS Code with the _Pico - Visual Studio Code_ shortcut, open your project, and head to the _Run/Debug_ tab.
1. Start OpenOCD from a command prompt launched with _Pico - Developer Command Prompt_:
   ```bat
   openocd -f interface/cmsis-dap.cfg -f target/rp2040.cfg -c "adapter speed 1000"
   ```
1. Select the "Pico Debug (Cortex-Debug with external OpenOCD)" configuration and click the green start button.

If you are running OpenOCD on another computer on the network, you can edit this line in `.vscode\launch.json` to point to it: `"gdbTarget": "localhost:3333"`.

### I de-selected the option to clone/copy examples at the end of the installation -- how do I get the examples now?
From a command prompt launched with _Pico - Developer Command Prompt_:
```bat
"%PICO_INSTALL_PATH%\pico-setup.cmd" "C:\Users\<username>\Documents\Pico"
```
Change the path to wherever you would like to copy the example code.

## Building with CMake

### CMake warns "The object file directory ... has _n_ characters. The maximum full path to an object file is 250 characters (see CMAKE_OBJECT_PATH_MAX). Object file ... cannot be safely placed under this directory. The build may not work correctly."
Ninja currently does not support long paths on Windows (Windows itself does.) The solution is to place your build directory in a shorter path. So, for example, you could create a folder like `C:\Pico`, then in your Visual Studio Code project `.vscode\settings.json` set `"cmake.buildDirectory"`. The file will look something like this: (excerpt)
```jsonc
{
  // ...
  "cmake.buildBeforeRun": true,
  "cmake.configureOnOpen": true,
  "cmake.configureSettings": {
    // ...
  },
  "cmake.generator": "Ninja",
  "cmake.buildDirectory": "C:/Pico/pico-examples-build",
  // ...
}
```

For command-line builds, when generating the build system, specify the build directory with the `-B` option:
```bat
cmake -G Ninja -S <path\to\project> -B C:\Pico\pico-examples-build
```

### When building the Bluetooth examples, I see a message saying "PyCryptodome required to calculate GATT Database Hash but not installed." How do I install this module?
The Python included with the installer is the embedded distribution, and installing additional modules is a bit more involved than usual. You will need to open a _Pico - Developer PowerShell_ prompt in **Administrator** mode (right-click the entry and select _Run as Administrator_.) Then use these commands to install the module:
```powershell
Add-Content -Path "$env:PICO_INSTALL_PATH\python\python*._pth" -Value 'import site'
Invoke-WebRequest "https://bootstrap.pypa.io/pip/pip.pyz" -OutFile pip.pyz
python pip.pyz install pycryptodome
```
PyCryptodome is included in the Python distribution with installer version 1.5.1 and above, so this fix is not needed for those versions.