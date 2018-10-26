## Warning: Reprogram your keyboard at your own risk.

If you've never flashed a micro-controller, this may be daunting. Flashing from a Windows computer can be difficult.

# Changing the Keymap

Keymap and Firmware files for your keyboard are located in the Code tab of this Repo. Upload the Keymap file for your keyboard to the [Keyboard Firmware Builder website](http://kbfirmware.com/).

Change it to your liking. Add layers, macros, or just rearrange a few keys. Just don't change anything in the **Wiring** or **Pins** tabs as this can result in a non-funcional keyboard after flashing.

Save your layout in the **Settings** tab.

Go to the **Compile** tab to download your updated firmware **.hex** file.

# Flashing the Firmware

## Windows

On Windows use **AVRDudess** to flash your keyboard, but we need to do some things first.

### Setup

**1.** Install **Bash Shell** [[Guide]](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/)

**2.** Install **WinAVR** [[Download]](https://sourceforge.net/projects/winavr/)

**3.** Install **AVRDudess** [[Download]](http://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/)

**4.** Copy the four **libusb0** files from your **WinAVR** installation folder...

![WinAVR Folder](https://i.imgur.com/bEYz3uO.png)


**5.** ...and paste them into your **AVRDudess** installation folder.

![AVRDudess Folder](https://i.imgur.com/9lrj6nO.png)

### Flashing with AVRDudess

**6.** In AVRDudess, change the **Programmer** and **MCU** dropdowns to match the following image, and select the .hex file that you want to flash to your keyboard.

![AVRDudess 01](https://i.imgur.com/ALl6vle.png)

**7.** Before putting your keyboard into bootloader mode, check which COM port your keyboard is connected to in the **Port** dropdown.

![AVRDudess 02](https://i.imgur.com/4FPLSlL.png)

**8.** Short the exposed pins on the underside of your keyboard with something metal to put it into bootloader mode. These 2 pins are the Ground (GND) and Reset (RST) pins of the Pro-Micro. The keyboard will remain in bootloader mode for only 8 seconds if it doesn't start the flashing process, so the next 2 steps needs to be performed quickly.

![Keyboard Reset Pins](https://i.imgur.com/h5n1heN.jpg)

**9.** Go to the **Port** dropdown again and you will see a new connection now that the keyboard is in bootloader mode. In this case it's COM10, but yours may be different and it may change. Select it.

![AVRDudess 03](https://i.imgur.com/AppxZQZ.png)

**10.**  Press the big **Program!** button. It only takes a few seconds to write the firmware to your keyboard.

![Program!](https://i.imgur.com/OCPGTBf.png)

## Congratulations

You've now updated the firmware on your keyboard!
