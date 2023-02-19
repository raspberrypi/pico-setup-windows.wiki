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
4. Start OpenOCD from a command prompt started with the _Pico - Developer Command Prompt_: `openocd -f interface/cmsis-dap.cfg -f target/rp2040.cfg -c "adapter speed 1000"`.
5. Select the "Pico Debug (Cortex-Debug with external OpenOCD)" configuration and click the green start button.

If you are running OpenOCD on another computer on the network, you can edit this line in `.vscode\launch.json` to point to it: `"gdbTarget": "localhost:3333"`.
