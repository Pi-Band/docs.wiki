Some of Raspberry Pi models have the ability to be recognized as a USB Ethernet gadget and allow you to connect to your Raspberry Pi from another computer via USB. Power is provided over USB, and your computer’s internet connection can be shared over USB as well.

This page describes how to set up Raspberry Pi as a USB Ethernet gadget. For ease and clarity, the Rasberry Pi which will be set up as a USB Ethernet gadget will be referred to as **Gadget Pi**, and the computer that will host the Gadget Pi will be referred to as **Host Device** even if it is (also) Raspberry Pi.

The instructions on this page have been tested with:
| Gadget Pi            | Gadget Pi OS                | Host Device           | Host Device OS               |
| -------------------- | --------------------------- | --------------------- | ---------------------------- |
| Raspberry Pi Zero 2W | Raspberry Pi OS 12 Bookworm | MacBook Pro M4 (2024) | macOS Sequoia 15.4.1         |
| Raspberry Pi Zero 2W | Raspberry Pi OS 12 Bookworm | Raspberry Pi 5        | Raspberry Pi OS 12  Bookworm |

<br />

## Requirements

- Gadget Pi - Raspberry Pi Zero W/2W (recommended) or Raspberry Pi 4/5. Note: Raspberry Pi 4/5 can only do USB Ethernet Gadget mode on its USB C port, and this means power supply could potentially be limited unless the Host Device has a USB port that supports USB Power Delivery (PD) and can provide 5A@5V output.
- Micro SD card for the Gadget Pi, 16GB or larger as needed.
- Host Device - Raspberry Pi 4/5, or Mac/Windows computer. Can also be Ubuntu computer and potentially iPad, iPhone, etc but these are not (yet) covered here.
- USB data cable (not a USB power cable which is designed solely for charging) to connect the Gadget Pi to Host Device.
- A computer with Graphic User Interface to flash Raspberry Pi OS image onto micro SD card e.g. Mac/Windows computer. This can be the same as the Host Device, even Raspberry Pi 4/5 with the Desktop version of Raspberry Pi OS running. If this computer does not have a built-in micro SD card reader/writer, you will also need a USB micro SD card reader/writer.

<br />

## Overview

1. [Setting up Gadget Pi](#setting-up-gadget-pi): How to prepare/configure Raspberry Pi OS for your Gadget Pi.

1. [Setting up Host Device](#setting-up-host-device): How to prepare your Host Device to use your Gadget Pi as a USB Ethernet Gadget.

1. [Connecting Gadget Pi to Host Device as a USB Ethernet Gadget](#connecting-gadget-pi-to-host-device-as-a-usb-ethernet-gadget): How to connect your Gadget Pi to your Host Device.

1. [Verifying Gadget Pi is working in USB Ethernet Gadget mode](#verifying-gadget-pi-is-working-in-usb-ethernet-gadget-mode): How to verify that your Gadget Pi is connected to your Host Device as a USB Ethernet Gadget.

1. [Sharing Host Device's internet connection with Gadget Pi](#sharing-host-devices-internet-connection-with-gadget-pi): How to share WiFi connection from your Host Device to your Gadget Pi.

1. [Troubleshooting](#troubleshooting): Coming soon...

1. [References](#references): The resources used to write this page.

<br />

## Setting up Gadget Pi

This section walks through how to prepare Raspberry Pi OS for your Gadget Pi.

You will only need to set up your Gadget Pi once, but as the process is partly Host Device dependent, you may need to revisit this section if you change your Host Device.

It is assumed that you are starting out with a fresh Operating System (OS). If your Gadget Pi already has OS installed, please refer to the notes provided alongside each step.

### On the computer you are using to flash Raspberry Pi OS image with

1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

   If you are using Raspberry Pi here, Raspberry Pi Imager is likely already installed and be found in Raspberry Pi Menu > Accessories.

1. Insert a micro SD card into your computer.

1. Using Raspberry Pi Imager, flash the latest Raspberry Pi OS image available for your Raspberry Pi model (Desktop or Lite, whichever is preferred) onto the micro SD card.

   When prompted about OS customisation, select EDIT SETTINGS and configure as follows:

   * **GENERAL**: Configure hostname, username and password, and locale. You don't need to configure wireless LAN but WiFi connection is useful when things don't go as expected and you need to diagnose and debug, and it can be disabled later if you find you don't need it.
   * **SERVICES**: Select the "Enable SSH" and "Use password authentication" options.
   * **OPTIONS**: Unselect the "Eject media when finished" option.

   After Raspberry Pi Imager has finished flashing, you should see the micro SD card mounted on your computer with the name **bootfs**. If you don't see it, the micro SD card may have been ejected, in which case, simply remove it from your computer and reinsert it back again.

   On the micro SD card, you should find the files named **config.txt**, **cmdline.txt** and **firstrun.sh**. You will edit these files next, using a plain text editor (e.g. Raspberry Pi OS Text Editor, macOS TextEdit, Windows Notepad) or terminal-based text editor (e.g. Nano, ne/The Nice Editor, Vim, Emacs).

   > :pencil2: **If your Gadget Pi already has OS installed**
   >
   > The **config.txt** and **cmdline.txt** files are located in the **/boot/firmware** directory, and you can edit those by logging into your Gadget Pi. The **firstrun.sh** file gets deleted after OS is installed (i.e. when you boot up for the first time with a fresh micro SD card), and so you won't find it on your system but you can still configure your Gadget Pi as USB Ethernet Gadget i.e. no need to re-install OS unless you want to!

1. Open **config.txt** with a plain text editor or terminal-based text editor, and add the following under `[all]` section at the bottom of the file.

   ```
   dtoverlay=dwc2
   ```

   Example: see [config.txt](https://github.com/Pi-Band/docs/blob/main/USB%20Ethernet%20Gadget/config.txt) for how the file content looks in its entirety after editing.

   > :pencil2: **If your Gadget Pi already has OS installed**
   >
   > The **config.txt** file is located in **/boot/firmware** directory. Edit it as above.

1. Open **cmdline.txt** with a plain text editor or terminal-based text editor, and add the following between `rootwait` and `quiet`.

   ```
   modules-load=dwc2,g_ether
   ```

   Example: see [cmdline.txt](https://github.com/Pi-Band/docs/blob/main/USB%20Ethernet%20Gadget/cmdline.txt) for how the file content looks in its entirety after editing.

   > :pencil2: **If your Gadget Pi already has OS installed**
   >
   > The **cmdline.txt** file is located in **/boot/firmware** directory. Edit it as above.

1. Open **firstrun.sh** with a plain text editor or terminal-based text editor, and find the line:

   ```
   rm -f /boot/firstrun.sh
   ```

   Immediately above this line, we will be adding a few blocks of bash code for creating network connections. **The code differs depending on whether you intend to use Raspberry Pi or Mac/Windows computer as your Host Device.**

   <details>
      <summary><b>Your Host Device is Raspberry Pi</b></summary>
      <br />
      
      Add the following to the **firstrun.sh** file, immediately above the `rm -f /boot/firstrun.sh` line:
      
      ```
      # Configurations for USB Ethernet Gadget
      # Source: https://forums.raspberrypi.com/viewtopic.php?t=376578&sid=f4a120510b092c81512e393bed2e1cf9#p2252557
      
      # Remove the rule setting gadget devices to be unmanaged
      cp /usr/lib/udev/rules.d/85-nm-unmanaged.rules /etc/udev/rules.d/85-nm-unmanaged.rules
      sed 's/^[^#]*gadget/#\ &/' -i /etc/udev/rules.d/85-nm-unmanaged.rules
      
      # Create a Network Manager connection file
      CONNFILE=/etc/NetworkManager/system-connections/usb0-dhcp.nmconnection
      UUID=$(uuid -v4)
      cat <<- EOF >${CONNFILE}
      	[connection]
      	id=usb0-dhcp
      	uuid=${UUID}
      	type=ethernet
      	interface-name=usb0
      	autoconnect-priority=100
      	autoconnect-retries=2
      	[ethernet]
      	[ipv4]
      	method=auto
      	[ipv6]
      	addr-gen-mode=default
      	method=auto
      	[proxy]
      	EOF
      
      # # NetworkManager will ignore nmconnection files with incorrect permissions so change them here
      chmod 600 ${CONNFILE}
      ```
      
      Example: see [firstrun-rpi-host.sh](https://github.com/Pi-Band/docs/blob/main/USB%20Ethernet%20Gadget/firstrun-rpi-host.sh) for how the file content looks in its entirety after editing. ⚠️ Do not rename your **firstrun.sh** file to match the name of the example file. If you rename your **firstrun.sh** to **firstrun-rpi-host.sh**, Raspberry Pi OS will not install on your Gadget Pi properly!

      > :pencil2: **If your Gadget Pi already has OS installed**
      >
      > The **firstrun.sh** file no longer exists on your system and so you will need to create the Network Manager connection file manually e.g. 
      >
      > ```
      > sudo nmcli con add con-name usb0-dhcp type ethernet ifname usb0 ipv4.method manual ipv4.address 10.0.0.2/24
      > ```
      >
      > The network connection created would need to be activated with `nmcli con up usb0-dhcp` command every time you boot up your Gadget Pi, or you could create a service to activate the connection automatically (to do this, refer to the steps in Setting up Host Device > Your Host Device is Raspberry Pi > Activate the new network connection).
      
   </details>

   <details>
      <summary><b>Your Host Device is Mac/Windows computer</b></summary>
      <br />
      
      Add the following to the **firstrun.sh** file, immediately above the `rm -f /boot/firstrun.sh` line:
      
      ```
      # Configurations for USB Ethernet Gadget
      # Source: https://forums.raspberrypi.com/viewtopic.php?t=376578&sid=f4a120510b092c81512e393bed2e1cf9#p2252557
      
      # Remove the rule setting gadget devices to be unmanaged
      cp /usr/lib/udev/rules.d/85-nm-unmanaged.rules /etc/udev/rules.d/85-nm-unmanaged.rules
      sed 's/^[^#]*gadget/#\ &/' -i /etc/udev/rules.d/85-nm-unmanaged.rules
      
      # Create a NetworkManager connection file that tries DHCP first
      CONNFILE1=/etc/NetworkManager/system-connections/usb0-dhcp.nmconnection
      UUID1=$(uuid -v4)
      cat <<- EOF >${CONNFILE1}
      	[connection]
      	id=usb0-dhcp
      	uuid=${UUID1}
      	type=ethernet
      	interface-name=usb0
      	autoconnect-priority=100
      	autoconnect-retries=2
      	[ethernet]
      	[ipv4]
      	dhcp-timeout=3
      	method=auto
      	[ipv6]
      	addr-gen-mode=default
      	method=auto
      	[proxy]
      	EOF
      
      # Create a NetworkManager connection file that assigns a Link-Local address if DHCP fails
      CONNFILE2=/etc/NetworkManager/system-connections/usb0-linklocal.nmconnection
      UUID2=$(uuid -v4)
      cat <<- EOF >${CONNFILE2}
      	[connection]
      	id=usb0-linklocal
      	uuid=${UUID2}
      	type=ethernet
      	interface-name=usb0
      	autoconnect-priority=50
      	[ethernet]
      	[ipv4]
      	method=link-local
      	[ipv6]
      	addr-gen-mode=default
      	method=auto
      	[proxy]
      	EOF
      
      # NetworkManager will ignore nmconnection files with incorrect permissions so change them here
      chmod 600 ${CONNFILE1}
      chmod 600 ${CONNFILE2}
      ```
      
      Example: see [firstrun-pc-host.sh](https://github.com/Pi-Band/docs/blob/main/USB%20Ethernet%20Gadget/firstrun-pc-host.sh) for how the file content looks in its entirety after editing. ⚠️ Do not rename your **firstrun.sh** file to match the name of the example file. If you rename your **firstrun.sh** to **firstrun-pc-host.sh**, Raspberry Pi OS will not install on your Gadget Pi properly!
      
      > :pencil2: **If your Gadget Pi already has OS installed**
      >
      > The **firstrun.sh** file no longer exists on your system and so you will need to create the Network Manager connection files manually e.g. 
      >
      > ```
      > sudo nmcli con add con-name usb0-dhcp type ethernet ifname usb0 connection.autoconnect-priority 100 connection.autoconnect-retries 2 ipv4.method manual ipv4.dhcp-timeout 3
      > ```
      >
      > and
      >
      > ```
      > sudo nmcli con add con-name usb0-linklocal type ethernet ifname usb0 connection.autoconnect-priority 50 ipv4.method link-local
      > ```
      >
      > The network connections created would need to be activated with `nmcli con up usb0-dhcp` and `nmcli con up usb0-linklocal` commands every time you boot up your Gadget Pi, or you could create a service to activate the connection automatically (to do this, refer to the steps in Setting up Host Device > Your Host Device is Raspberry Pi > Activate the new network connection).
      
   </details>

1. Eject the micro SD card from your computer.
   
### On your Gadget Pi
   
1. Make sure your Gadget Pi is not connected to power supply.

1. Insert the micro SD card into it. **Don't boot up your Gadget Pi just yet!**

<br />

## Setting up Host Device

This section walks through how to prepare your Host Device to use your Gadget Pi as a USB Ethernet Gadget.

You will only need to set up your Host Device once, but as the process is Host Device dependent, you may need to revisit this section if you change your Host Device. 

The method differs depending on whether your Host Device is Raspberry Pi or Mac or Windows computer.

<details>
   <summary><b>Your Host Device is Raspberry Pi</b></summary>
   <br />

   1. Log into your Host Device.

   2. Using Network Manager, create a new network connection by running.

      You can name the new network connection as you wish, simply change the `con-name` parameter value (the **usb0-dhcp** bit) to the name of your choice.
      
      ```
      sudo nmcli con add con-name usb0-dhcp type ethernet ifname usb0 ipv4.method shared
      ```
   
      The above command creates a new connection file at **/etc/NetworkManager/system-connections/con-name.nmconnection** (the **con-name** part being the name you supplied for the `con-name` parameter above), which you can edit if you ever need to re-configure the connection.

   1. Activate the new network connection.

      You can either activate the new connection just for now or set up your Host Device to activate the new connection automatically whenever it boots up.

      **(a) Activate the new connection for now (and as necessary in future)**
      
      If the name of your connection -- the one you supplied as `con-name` when creating the connection -- is different, make sure to replace the **usb0-dhcp** part:
      
      ```
      nmcli con up usb0-dhcp
      ```

      **(b) Set up to activate the new connection automatically whenever your Host Device boots up**

      Create a bash script that activates the connection. You can create the script with the name and location as you wish, but for clarity here, the script is named **usb-ethernet-gadget.sh** and created in the **/usr/local/sbin** directory:

      ```
      sudo nano /usr/local/sbin/usb-ethernet-gadget.sh
      ```
      
      Add the following to the bash script file (if the name of your connection -- the one you supplied as `con-name` when creating the connection -- is different, make sure to replace the **usb0-dhcp** part):
      
      ```
      #!/bin/bash
      
      nmcli con up usb0-dhcp
      ```
      
      Make the bash script executable:

      ```
      sudo chmod a+rx /usr/local/sbin/usb-ethernet-gadget.sh
      ```
      
      Create a new service to automatically execute the bash script whenever your Host Device boots up:

      ```
      sudo nano /lib/systemd/system/usb-ethernet-gadget.service
      ```
      
      Add the following to the service file:
      
      ```
      [Unit]
      Description=My USB Ethernet gadget
      After=NetworkManager.service
      Wants=NetworkManager.service
      
      [Service]
      Type=oneshot
      RemainAfterExit=yes
      ExecStart=/usr/local/sbin/usb-ethernet-gadget.sh
      
      [Install]
      WantedBy=sysinit.target
      ```
      
      Enable the new service:
      
      ```
      sudo systemctl enable usb-ethernet-gadget.service
      ```

   4. Reboot your Host Device.

</details>

<details>
   <summary><b>Your Host Device is Mac computer</b></summary>
   <br />

   Nothing to do here!

</details>

<details>
   <summary><b>Your Host Device is Windows computer</b></summary>
   <br />
   
   1. Install **[Bonjour Print Services for Windows](https://support.apple.com/en-gb/106380)** which is needed for resolving the `.local` address you will be using to ping and SSH into your Gadget Pi.
   
   1. Install **Windows RNDIS Driver** which is needed for detecting/recognizing your Gadget Pi as a USB Ethernet/RNDIS Gadget.

      The following articles may be of help:
      
      * [Installing the RNDIS driver on Windows 11 to use USB Raspberry Pi as network attached](https://joe.blog.freemansoft.com/2022/11/installing-rndis-driver-on-windows-11.html) - uses ACER USB Ethernet/RNDIS Driver, despite the article title, covers Windows 10 as well.
         
      * [PrinCube Windows USB Driver](https://github.com/dukelec/mbrush/tree/master/doc/win_driver) - uses a driver developed for [MBrush](https://github.com/dukelec/mbrush/tree/master) but works for other USB ethernet gadgets.

</details>

<br />

## Connecting Gadget Pi to Host Device as a USB Ethernet Gadget

This section walks through how to connect your Gadget Pi to your Host Device using a USB data cable.

1. Make sure your Gadget Pi is powered down. If not already, insert the micro SD card you flashed/customised earlier.

1. Your Host Device can be either powered up or down. If your Host Device is powered up, your Gadget Pi will start booting up as soon as it is plugged in. If you prefer to allow yourself some time to double-check your cabling, power down your Host Device.

1. Plug your Gadget Pi into Host Device with a USB data cable.

   **If your Gadget Pi is Raspberry Pi 4/5**:

   - Connect the USB-C end to the power supply port on your Gadget Pi.
   - Connect the other USB-A or USB-C end to your Host Device. The USB port on your Host Device needs to support USB Power Delivery (PD) (or your Gadget Pi will not boot up) and can provide 5A@5V output (or your Gadget Pi may not have enough power supply).

   **If your Gadget Pi is Raspberry Pi Zero**:

   - Connect the micro USB end to the **USB (not power supply) port** on your Gadget Pi.
   - Connect the USB-A or USB-C end to your Host Device.

1. Power up your Host Device (if it isn't already) and your Gadget Pi should start booting up immediately. Give your Gadget Pi 3-5 minutes to fully boot up.

<br />

## Verifying Gadget Pi is working in USB Ethernet Gadget mode

This section walks through some steps to verify that your Gadget Pi is connected to your Host Device as a USB Ethernet Gadget.

You will need to have at hand the hostname, username and password for your Gadget Pi (which were set when flashing Raspberry Pi OS onto your micro SD card).

1. Check that your Gadget Pi is detected/recognized by your Host Device as a USB Ethernet Gadget.

   The method differs depending on whether your Host Device is Raspberry Pi or Mac/Windows computer.

   <details>
      <summary><b>Your Host Device is Raspberry Pi</b></summary>
      <br />
      
      Open a terminal window and run the command:
      
      ```
      lsusb
      ```
       
      The output of the command should include a line for Ethernet/RNDIS Gadget like this:
      
      ```
      Bus 003 Device 007: ID 0525:a4a2 Netchip Technology, Inc. Linux-USB Ethernet/RNDIS Gadget
      ```
         
   </details>
   
   <details>
      <summary><b>Your Host Device is Mac computer</b></summary>
      <br />
      
      Go to System Preferences > Network and check that **RNDIS/Ethernet Gadget** is listed as a service. If your Gadget Pi has been detected/recognised by your Host Device, the status dot for the **RNDIS/Ethernet Gadget** service will be green ('connected') or amber ('ready'). If your Gadget Pi is not detected, the status dot will be red.
      
   </details>
   
   <details>
      <summary><b>Your Host Device is Windows computer</b></summary>
      <br />
      
      Go to Device Manager > Network adaptors and check that **USB Ethernet/RNDIS Gadget** is listed and it .
      
      If **USB Ethernet/RNDIS Gadget** is not listed, check Device Manager > Ports (COM & LTP) and see if your Gadget Pi is detected/recognized as a generic USB COM device e.g. appear as **USB Serial Device (COM5)** (the COM5 bit may be different). If this is the case, it may be that your Host Device does not have the required **Windows RNDIS Driver** installed -- see the instructions for Windows in the [Setting up Host Device section](#setting-up-host-device) above.
      
   </details>

1. Check that your Gadget Pi is accessible.

   On your Host Device, open a terminal window and ping your Gadget Pi.

   Make sure to replace the `YOUR_GADGETPI_HOSTNAME` part with the hostname of your Gadget Pi.

   ```
   ping YOUR_GADGETPI_HOSTNAME.local
   ```

   If your Gadget Pi is accessible, you should see an output like this:

   ```
   PING gadget-pi.local (10.42.0.92) 56(84) bytes of data.
   64 bytes from 10.42.0.92 (10.42.0.92): icmp_seq=1 ttl=64 time=0.255 ms
   64 bytes from 10.42.0.92 (10.42.0.92): icmp_seq=2 ttl=64 time=0.247 ms
   64 bytes from 10.42.0.92 (10.42.0.92): icmp_seq=3 ttl=64 time=0.197 ms
   ```
   
   The IP address you see in the output is that of your Gadget Pi (which may be different to the one you see above) .
   
   If the output is an error message like the following, wait a few more minutes and try again. It can take a minute or so for an IP address to be assigned to your Gadget Pi.
   
   ```
   ping: gadget-pi.local: Name or service not known
   ```

1. Check that your Gadget Pi is accessible using SSH.

   On your Host Device, open a terminal window and SSH into your Gadget Pi.

   Make sure to replace the `YOUR_GADGETPI_USERNAME` and `YOUR_GADGETPI_HOSTNAME` parts with the username and hostname for your Gadget Pi.

   ```
   ssh YOUR_GADGETPI_USERNAME@YOUR_GADGETPI_HOSTNAME.local
   ```
   
1. Turn off WiFi on your Host Device and go through the steps above again.
   
   If your Gadget Pi is working as a USB Ethernet Gadget, all the checks above should still test successfully.

<br />

## Sharing Host Device's internet connection with Gadget Pi

The section walks through how to share WiFi connection from your Host Device to your Gadget Pi.

It is assumed that your Gadget Pi has already been [verified to be working as a USB Ethernet Gadget](#verifying-gadget-pi-is-working-in-usb-ethernet-gadget-mode).

⚠️ Sharing of internet connection may not be possible in some circumstances such as where the WiFi service or your Host Device is provided and managed by your organisation.

### Enable internet connection sharing on your Host Device

You will only need to do this once, but as the process is Host Device dependent, you may need to revisit here if you change your Host Device.

The method differs depending on whether your Host Device is Raspberry Pi or Mac or Windows computer.

<details>
   <summary><b>Your Host Device is Raspberry Pi</b></summary>
   <br />
   
   Nothing to do here!
   
</details>

<details>
  <summary><b>Your Host Device is Mac computer</b></summary>
   <br />
   
   Go to System Preferences > Sharing > Internet Sharing and configure as follows:
   
   * **Sharing your connection from**: WiFi
   * **To devices using**: RNDIS/Ethernet Gadget
   * **Internet Sharing**: on
   
</details>

<details>
   <summary><b>Your Host Device is Windows computer</b></summary>
   <br />
   
   1. Go to Device Manager > Network adaptors and identify your Gadget Pi's network adapter by searching for USB Ethernet/RNDIS Gadget. Note the name of the network adapter. 
   
   1. Go to Control Panel > Network and Internet > Network Connections, and right click on the network you want to share, and go to Properties > Sharing.
   
   1. Select **Allow other network users to connect through this computer’s Internet connection** and enter your Gadget Pi's network adapter name for **Home network connection**.
   
</details>

### Verify your Gadget Pi is using your Host Device's internet connection

1. Ping your Gadget Pi from your Host Device.

   You should see an output like this:

   ```
   PING gadget-pi.local (10.42.0.92) 56(84) bytes of data.
   64 bytes from 10.42.0.92 (10.42.0.92): icmp_seq=1 ttl=64 time=0.255 ms
   64 bytes from 10.42.0.92 (10.42.0.92): icmp_seq=2 ttl=64 time=0.247 ms
   64 bytes from 10.42.0.92 (10.42.0.92): icmp_seq=3 ttl=64 time=0.197 ms
   ```
   
   Note the IP address in the output e.g. 10.42.0.92 in the above output.

1. SSH into your Gadget Pi from your Host Device. For the next several steps, you will be working on your Gadget Pi connected remotely via SSH.
   
1. Check the IP address assigned to your Gadget Pi.

   ```
   hostname -I
   ```
   
   If you have WiFi enabled on your Gadget Pi, the output should list two IP addresses like this:
   
   ```
   10.42.0.92 192.168.1.149
   ```
   
   The first IP address should match the IP address you noted earlier in Step 1 above.

1. Check WiFi status on your Gadget Pi.
   
   ```
   sudo rfkill list
   ```
   
   The output will show all wireless devices, including WiFi (Wireless LAN), and their soft/hard block status like this:
   
   ```
   0: hci0: Bluetooth
   	Soft blocked: no
   	Hard blocked: no
   1: phy0: Wireless LAN
   	Soft blocked: no
   	Hard blocked: no
   ```
   
   The output above shows that WiFi is enabled.

1. Disable WiFi on your Gadget Pi.
   
   ```
   sudo rfkill block wifi
   ```

1. Check that WiFi is disabled on your Gadget Pi.
   
   ```
   sudo rfkill list
   ```
   
   The output should indicate WiFi is now blocked like this:
   
   ```
   0: hci0: Bluetooth
   	Soft blocked: no
   	Hard blocked: no
   1: phy0: Wireless LAN
   	Soft blocked: yes
   	Hard blocked: no
   ```

1. Check the IP address assigned to your Gadget Pi again.
   
   ```
   hostname -I
   ```
   
   The output should now only list one IP address like this:
   
   ```
   10.42.0.92
   ```
   
   The IP address should match the IP address you noted earlier in Step 1 above.

1. Verify that your Gadget Pi can still access the internet with WiFi disabled.
   
   ```
   curl https://poptart.spinda.net
   ```
   
   If you see a certain animation playing in your terminal window, all is good.
   
   Press Ctrl+C to stop and exit the command.

1. You can now log out of your Gadget Pi and return to your Host Device.
   
   ```
   logout
   ```

<br />

## Troubleshooting

Coming soon...

<br />

## References

* [USB Ethernet Gadget A Beginner's Guide](https://github.com/thagrol/Guides/blob/main/ethernetgadget.pdf)
* [[HOWTO] Headless configuration of a Raspberry Pi using USB Ethernet Gadget on Bookworm](https://forums.raspberrypi.com/viewtopic.php?t=376578&sid=f4a120510b092c81512e393bed2e1cf9#p2252557)
