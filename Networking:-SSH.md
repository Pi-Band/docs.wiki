SSH (Secure SHell or Secure Socket Shell) provides secure access to a terminal session on your Raspberry Pi.

You will need to have at hand the username, password and hostname for your Raspberry Pi. If you are unsure of the hostname, log into your Raspberry Pi and run the following command in a terminal window:

```
hostname
```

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

## Connect to your Raspberry Pi with SSH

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
   
   If you are connecting to your Raspberry Pi with SSH for the first time, you may see a message like this:

   ```
   The authenticity of host 'raspberrypi.local (fe80::5a8a:55c8:e127:36e8%en0)' can't be established.
   ED25519 key fingerprint is SHA256:Yy45wWx+5AKJXi/5JunPQEHNiC6ffAlnwQLG+UrdIrI.
   This key is not known by any other names.
   Are you sure you want to continue connecting (yes/no/[fingerprint])?
   ```

   Type `yes` and press the Enter key.
   
   When prompted, enter your username and password for your Raspberry Pi.

   Once you are successfully logged into your Raspberry Pi, the prompt in your terminal window would have changed to your Raspberry Pi username and hostname e.g. `me@raspberrypi:~ $`.

1. When you are ready to logout of your Raspberry Pi, type `logout` into the terminal window and press the Enter key.
