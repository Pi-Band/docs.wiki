SSH (Secure SHell or Secure Scoket Shell) provides secure access to a terminal session on your Raspberry Pi.

<br />

## Enable SSH server on your Raspberry Pi

1. Open a terminal window on your Raspberry Pi.

1. Start the **Raspberry Pi Software Configuration Tool**.

   ```
   sudo raspi-config
   ```

1. Navigate to **Interface Options > SSH** and select **\<Yes>** to enabling SSH server and then **\<OK>** to confirm. You will be taken back to the start screen of the Raspberry Pi Software Configuration Tool.

1. Close the Raspberry Pi Software Configuration Tool by selecting **\<Finish>**.

1. Log out of your Raspberry Pi.

   ```
   logout
   ```

<br />

## Connect to your Raspberry Pi using SSH

1. Make sure your Raspberry Pi is powered up.

1. Open a terminal window on your computer*.

   \* This is the computer from which you are accessing your Raspberry Pi via SSH.

   The prompt in your terminal window should indicate your username on your computer e.g. `kunika@mymac ~ %` or `C:\Users\kunika>`.

1. Log into your Raspberry Pi from your computer.

   ```
   ssh YOUR_RASPBERRYPI_USERNAME@YOUR_RASPBERRYPI_HOSTNAME.local
   ```

   Make sure to replace the `YOUR_RASPBERRYPI_USERNAME` and `YOUR_RASPBERRYPI_HOSTNAME` parts with your Raspberry Pi's username and hostname. For example, with the username **me** and hostname **raspberrypi**, the command would look like this:

   ```
   ssh me@raspberrypi.local
   ```

   If you are unsure of the hostname, log into your Raspberry Pi and run the following command in a terminal window:

   ```
   hostname
   ```

   Once you are successfully logged into your Raspberry Pi, the prompt in your terminal window would have changed to your Raspberry Pi username and hostname e.g. `me@raspberrypi:~ $`.

1. When you are ready to logout of your Raspberry Pi, type `logout` into the terminal window and press the Enter key.
