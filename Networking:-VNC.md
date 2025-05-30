VNC (Virtual Network Computing) provides secure graphical remote access to Raspberry Pi from another computer such as Mac/Ubuntu/Windows system, even Raspberry Pi or iOS/Android phone/tablet.

:warning: To use VNC, your Raspberry Pi would need to have the desktop version of Raspberry Pi OS installed.

<br />

## Enable VNC server on your Raspberry Pi

1. Open a terminal window on your Raspberry Pi.

2. Start the **Raspberry Pi Software Configuration Tool**.

   ```
   sudo raspi-config
   ```

3. Navigate to **Interface Options > VNC** and select **\<Yes>** to enabling VNC server and then **\<OK>** to confirm. You will be taken back to the start screen of the Raspberry Pi Software Configuration Tool.

4. Close the Raspberry Pi Software Configuration Tool by selecting **\<Finish>**.

5. Log out of your Raspberry Pi.

   ```
   logout
   ```

## Install VNC client on your computer*

\* This is the computer from which you are accessing your Raspberry Pi via VNC.

Install a VNC client of your choice such as [RealVNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) or [TigerVNC](https://tigervnc.org/).

<br />

## Connect to your Raspberry Pi using VNC client

1. Make sure your Raspberry Pi is powered up.

2. Open the VNC client on your computer.

   When opening RealVNC Viewer for the first time, you may see a prompt to **Sign in to get started**. You can skip this and click on the **Use VNC Viewer without signing in** link (small and easily missed but the link is located below the Privacy Policy link).

3. Enter your Raspberry Pi's hostname suffixed with `.local` e.g. `raspberrypi.local` and press the Enter key.

   If you see **Identity Check** (RealVNC Viewer) or **Unexpected server certificate** (TigerVNC) window pop-up, click the **Continue** or **Yes** button.

4. In the Authentication window, enter your username and password for your Raspberry Pi, and click the **OK** button.

5. A new window will open with your Raspberry Pi's desktop. To logout, close the window.