Pimoroni HyperPixel 4.0 is a high-resolution, high-speed 4.0" TFT display for your Raspberry Pi with optional capacitive multi-touch.

Product page: https://shop.pimoroni.com/products/hyperpixel-4 \
GitHub repository: https://github.com/pimoroni/hyperpixel4

<br />

The instructions on this page have been tested with:
| HyperPixel 4.0 version | Raspberry Pi model | Raspberry Pi OS |
| ---------------------- | ------------------ | --------------- |
| Rectangle              | Raspberry Pi 5     | Bookworm        |

<br />

## Requirements

* Any 40-pin version of Raspberry Pi, including Pi Zero and Pi Zero W.
* An extension header to connect.

HyperPixel 4.0 uses all of Raspberry Pi's GPIO pins, so it is not generally possible to use it in conjunction with other HATs/pHATs and devices that connect via the GPIO. It does however break out the software I2C bus (i2c 3) which you can share with the touchscreen controller (see [pinout](https://pinout.xyz/pinout/hyperpixel4) and [this forum post](https://forums.pimoroni.com/t/using-the-alternate-i2c-interface-on-hyperpixel-4-0/25425)).

<br />

## Installation

The installation method differs depending on the version of Raspberry Pi OS installed on your Raspberry Pi. **The steps covered here are for Raspberry Pi OS Bookworm or newer**. For Raspberry Pi OS Bullseye or older, see [Primoroni's instructions](https://github.com/pimoroni/hyperpixel4). 

1. Log into your Raspberry Pi and open a terminal window.

1. Apply any pending Raspberry Pi OS updates.

   ```
   sudo apt update && sudo apt upgrade
   ```

1. Open **/boot/firmware/config.txt** and add the following under **[all]** section at the bottom of the file:

   ```
   # Pimoroni HyperPixel 4.0 HAT
   dtoverlay=vc4-kms-dpi-hyperpixel4
   ```

   :bulb: If you are starting with a fresh Raspberry Pi OS image, you can edit the **config.txt** on your micro SD card as above after flashing the image and before ejecting your micro SD card and inserting it into your Raspberry Pi.

1. Power down your Raspberry Pi.

1. Attach HyperPixel 4.0 to your Raspberry Pi. The GPIO pin header (with the sticky up pins) on your Raspberry Pi connects to the GPIO socket header (with holes for the sticky up pins to go in) on HyperPixel 4.0, and **there is a right way and a wrong way to connect** the headers. HyperPixel 4.0 uses both the 3v3 and 5v pins/sockets, which are located at the left end of GPIO header on both Raspberry Pi (looking at it with the GPIO pin header at the top and the power supply and HDMI ports at the bottom) and HyperPixel 4.0 (looking at it facing the display and with the GPIO socket header at the top). Make sure your HyperPixel 4.0 is attached covering your Raspberry Pi (like the image below) and the headers are fully connected:
   
   <p align="center"><img src="https://github.com/user-attachments/assets/25f714b8-27c7-4ed7-a1d1-4642aae289b5" alt="Pimoroni HyperPixel4 attached to Raspberry Pi" width="30%"/></p>
      
   <sub><sup>Source: [Pimoroni](https://shop.pimoroni.com/cdn/shop/products/HyperPixel_4.0_4_of_7_1500x1500_crop_center.JPG?v=1559725080)<sup><sub>

1. Power up your Raspberry Pi.

<br />

## Change orientation

By default, HyperPixel 4.0 will be in portrait mode (with Raspberry Pi's USB ports at the top and micro SD card slot/Power button at the bottom). To change the orientation:

1. Open the **Screen Configuration** tool (Raspberry Pi Menu > Preferences).

   HyperPixel 4.0 uses DPI (Display Parallel Interface) interface and so it would appear with the "DPI-" prefix followed by a number e.g. **DPI-1**.

   <p align="center"><img src="https://github.com/user-attachments/assets/6364aa73-0bcb-492d-8ecf-afabc13eae0e" alt="Configuring display orientation with Raspberry Pi Screen Configuration tool" width="24%" /></p>

1. Right click on the rectangle indicating your HyperPixel 4.0  (or if you are using HyperPixel 4.0, press and hold for a couple of seconds and release), and from the submenu select **Orientation**.

   <p align="center"><img src="https://github.com/user-attachments/assets/fedee371-3ac4-4b23-98b6-5cf0824b24be" alt="Raspberry Pi Screen Configuration: Orientation options" width="24%" /></p>

1. Select your desired rotation and click on the **Apply** button.

   **Normal** is the default orientation, which for HyperPixel 4.0 is portrait and based on this: 
   * **Left** rotates 90 degrees counter clockwise.
   * **Inverted** rotates 180 degrees clockwise i.e. flipped upside down.
   * **Right** rotates 90 degrees clockwise.

   If you are using HyperPixel 4.0 in portrait mode, the Apply button may not be immediately visible because the Screen Configuration window extends outside the display (as seen in the screenshot above) - in which case, drag the Screen Configuration window and move the Apply button into your view.

   <p align="center"><img src="https://github.com/user-attachments/assets/56d2f75d-b3f4-4bdb-aae9-485f56f987ba" alt="Raspberry Pi Screen Configuration: Selecting and applying orientation" width="24%" /></p>

1. You will see a preview of the orientation you selected. If you are happy with the preview, click the OK button. If you don't click the OK button within 10 seconds, the display reverts back to the current orientation (same as clicking the Cancel button).

   <p align="center"><img src="https://github.com/user-attachments/assets/becb2757-6388-424a-bb25-3581b9c16bd1" alt="Raspberry Pi Screen Configuration: Previewing orientation" width="40%" /></p>

1. Click the **Close** button to exit the **Screen Configuration** tool.

<br />

## Configure on-screen keyboard

Raspberry Pi OS should autodetect the screen and enable the on-screen keyboard but the autodetection doesn't always work e.g. not enabled for the Raspberry Pi login screen. To change the on-screen keyboard setting:

1. Open the **Raspberry Pi Configuration** tool (Raspberry Pi Menu > Prerferences).

1. Select the **Display** tab, and configure the **On-screen keyboard** as desired:
   * **Enabled always**: On-screen keyboard is always enabled.
   * **Enabled if touchscreen found**: Autodetect (default).
   * **Disabled**: On-screen keyboard is always disabled.

   <p align="center"><img src="https://github.com/user-attachments/assets/a38f8757-f2ce-4e76-ab6e-932fd7ddc952" alt="Configuring on-screen keyboard with Raspberry Pi Screen Configuration tool" width="40%" /></p>

1. Click the **OK** button to exit the **Raspberry Pi Configuration** tool.

<br />

## Configure screen blanking

Screen blanking puts a display to sleep automatically after a certain period of time of inactivity. HyperPixel 4.0 is an IPS TFT display which can experience screen burn (noticeable discolouration or ghosting of a previously displayed image), so screen blanking is usually recommended. To enable or disable screen blanking:

1. Open the **Raspberry Pi Configuration** tool (Raspberry Pi Menu > Prerferences).

1. Select the **Display** tab, and configure **Screen Blanking** as desired.

   <p align="center"><img src="https://github.com/user-attachments/assets/66e1e625-f9a9-4537-8e27-f87b3a7d5594" alt="Configuring screen blanking with Raspberry Pi Screen Configuration tool" width="40%" /></p>

1. Click the **OK** button to exit the **Raspberry Pi Configuration** tool.

