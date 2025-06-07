Remote GPIO allows a computer to interact with and control the GPIO (General Purpose Input/Output) pins of another device, like Raspberry Pi, remotely over a network rather than directly from the device itself.

<br />

## Requirements

- Raspberry Pi, as a remote device or [USB Ethernet Gadget](https://github.com/Pi-Band/docs/wiki/Make:-USB-Ethernet-Gadget).
- Controller computer. This is the computer from which Raspberry Pi's GPIO pins are controlled, and can be Raspberry Pi or Mac/Windows/Linux computer.

<br />

## Set up Raspberry Pi

1. Enable Remote GPIO.

   - **Desktop method**: Open **Raspberry Pi Configuration** tool (Raspberry Pi Menu > Preferences), select the **Interface** tab, and check the **enabled** option for Remote GPIO.

   - **Command line method**: Open **Raspberry Pi Software Configuration Tool** in a terminal window (run `sudo raspi-config`), navigate to **Interface Options** ad enable Remote GPIO.

1. Install **pigpio**.

   If your Raspberry Pi is running the desktop version of Raspberry Pi OS, **pigpio** is likely already installed, verify with:

   ```
   apt list --installed | grep pigpio
   ```

   In the output, you should find the line:

   ```
   pigpio/stable,now 1.79-1+rpt1 arm64 [installed]
   ```
   
   If your Raspberry Pi is running the lite version of Raspberry Pi OS or another OS, you will need to install **pigpio**:

   ```
   sudo apt install pigpio
   ```

1. Enable **pigpio** daemon.

   ```
   sudo systemctl enable pigpiod
   ```

<br />

## Set up the controller computer

1. Check that you have **pip** installed.

   ```
   python3 -m pip --version
   ```
   
   If **pip** is already installed, you'll see the version number.
   
   If you don't have **pip** installed, install it (see https://pip.pypa.io/en/stable/installation/).

1. Install **gpiozero** and **pigpio**.

   You can install these packages in a virtual environment e.g.

   ```
   .virtualenv/bin/pip install gpiozero pigpio
   ```

   Or globally:

   - **Raspberry Pi OS or Linux**
   
      ```
      sudo apt update && sudo apt install python3-gpiozero python3-pigpio
      ```
   
   - **macOS**

      ```
      python3 -m pip install gpiozero pigpio
      ```

   - **Windows**

      ```
      pip install gpiozero pigpio
      ```
 
<br />

## Usage

- [Pimoroni Blinkt! via Remote GPIO](https://github.com/Pi-Band/docs/tree/main/Remote%20GPIO/blinkt)
- [Remote GPIO Recipes](https://gpiozero.readthedocs.io/en/stable/recipes_remote_gpio.html)

<br />

## References

- [GPIO Zero documentation](https://gpiozero.readthedocs.io/en/stable/index.html)
- [Remote control GPIO on a Raspberry Pi with GPIO Zero](https://magazine.raspberrypi.com/articles/remote-control-gpio-raspberry-pi-gpio-zero)
- [Raspberry Pi Zero GPIO expander](https://bennuttall.com/raspberry-pi-zero-gpio-expander/)
- [GPIO expander: access a Pi’s GPIO pins on your PC/Mac](https://www.raspberrypi.com/news/gpio-expander/)
