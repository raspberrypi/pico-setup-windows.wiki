If you don't have a Raspberry Pi Debug Probe, you can make your own using a second Raspberry Pi Pico.

For creating a PicoProbe (the debug hardware) as 'Pico A' and the unit under test as 'Pico B' connect:

* Pico A GND -> Pico B GND
* Pico A GP2 -> Pico B SWCLK
* Pico A GP3 -> Pico B SWDIO
* Pico A GP4/UART1 TX -> Pico B GP1/UART0 RX
* Pico A GP5/UART1 RX -> Pico B GP0/UART0 TX

Don't forget you have to power both Picos.

On 'Pico A' hold the button and insert the USB (connected to the Windows PC), then copy [picoprobe.uf2](https://github.com/raspberrypi/picoprobe/releases/latest/download/picoprobe.uf2) onto the drive created.