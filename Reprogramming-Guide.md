## Warning: Reprogram your keyboard at your own risk.

If you've never flashed a micro-controller, this may be daunting. Flashing from a Windows computer can be difficult.

# Changing the Keymap

Keymap and Firmware files for your keyboard are located in the Code tab of this Repo. Upload the Keymap file to the [Keyboard Firmware Builder website](http://kbfirmware.com/).

Change it to your liking. Add layers, macros, or just rearrange a few keys. Just don't change anything in the **Wiring** or **Pins** tabs as this can result in a non-funcional keyboard.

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

