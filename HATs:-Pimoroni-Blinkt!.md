Pimoroni Blinkt! is a compact add-on for Raspberry Pi that features eight APA102 RGB LEDs, allowing for independent control of each LED for various lighting effects and notifications.

Product page: https://shop.pimoroni.com/products/blinkt \
GitHub repository: https://github.com/pimoroni/blinkt \
Documentation: http://docs.pimoroni.com/blinkt/

<br />

The instructions on this page have been tested with:
| Raspberry Pi model   | Raspberry Pi OS |
| -------------------- | --------------- |
| Raspberry Pi Zero 2W | Bookworm        |
| Raspberry Pi 5       | Bookworm        |

<br />

## Requirements
* Any 40-pin version of Raspberry Pi, including Pi Zero and Pi Zero W.

<br />

## Installation of Pimoroni Blinkt!

**There is a right way and a wrong way** to attach Blinkt! to Raspberry Pi. See the **Joining the Blinkt! to your Raspberry Pi** section in [Beginning with Blinkt!](https://learn.pimoroni.com/article/beginning-with-blinkt) - read it carefully before you smell your Blinkt! get fried :fire::skull:

<br />

## Installation of Pimoroni Blinkt! library

The installation method differs depending on the version of Raspberry Pi OS installed on your Raspberry Pi. **The steps covered here are for Raspberry Pi OS Bookworm or newer**. For Raspberry Pi OS Bullseye or older, see [Primoroni's instructions](https://github.com/pimoroni/blinkt).

1. Open a terminal window on your Raspberry Pi.

1. Create a Python virtual environment for Pimoroni projects, if it doesn't already exist.

   ```
   python3 -m venv --system-site-packages ~/.virtualenvs/pimoroni
   ```

1. Activate the virtual environment.

   ```
   source ~/.virtualenvs/pimoroni/bin/activate
   ```
   
   Once the virtual environment is activated, your terminal prompt will be prefixed by `(pimoroni)` to remind you that you are working in a specific Python virtual environment.

1. Install [gpiodevice](https://pypi.org/project/gpiodevice/) library.

   ```
   pip install gpiodevice
   ```

1. Make sure the [RPi.GPIO](https://pypi.org/project/RPi.GPIO/) package is not present to cause conflict with [rpi-lgpio](https://pypi.org/project/rpi-lgpio/) package.

   ```
   pip uninstall RPi.GPIO
   ```

1. Clone the Repackage branch of the blinkt code repository in the desired directory e.g. Downloads.

   ```
   git clone -b repackage https://github.com/pimoroni/blinkt.git ~/Downloads/blinkt
   ```

1. Move to the downloaded repository and install blinkt.

   ```
   cd ~/Downloads/blinkt/ && ./install.sh
   ```

   The installer script may output a warning like the following:

   ```
   ⚠ WARNING: Oops! It looks like /boot/config.txt is not a link to /boot/firmware/config.txt
   ⚠ WARNING: You might want to fix this!
   Using config.txt in /boot/firmware
   ```
  
   You can safely ignore this as long as the warning is followed by the line `Using config.txt in /boot/firmware`.

   Respond **y** (yes) or **n** (no) to installing examples and/or documentation as preferred.
   
   By default, examples and documentation are installed in `~/Pimoroni/blinkt` directory. If you ever want to uninstall blinkt :scream: :sob:, a bash script to uninstall blinkt from your system (uninstall.sh) is also provided in the directory.

1. Verify the installation by running a couple of examples (see below)!

<br />

## Running example scripts

1. Activate the Pimoroni Python virtual environment, if you haven't already.

   ```
   source ~/.virtualenvs/pimoroni/bin/activate
   ```

   Once the virtual environment is activated, your terminal prompt will be prefixed by `(pimoroni)` to remind you that you are working in a specific Python virtual environment.

1. Navigate to the examples folder inside the blinkt installation directory.

   ```
   cd ~/Pimoroni/blinkt/examples
   ```

1. Run a script in the examples folder.

   ```
   python rainbow.py
   ```

   Press Ctrl+C to stop and exit the script.


1. Once you have finished running the examples and/or working in the Pimoroni Python virtual environment, make sure to deactivate/exit it.

   ```
   deactivate
   ```

