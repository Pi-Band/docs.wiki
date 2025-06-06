Samba is an open-source implementation of the SMB (Server Message Block) protocol that allows sharing of files and printers over a network.

1. Install Samba.

   ```
   sudo apt install samba samba-common-bin
   ```

1. Configure Samba share.

   Open the file **/etc/samba/smb.conf** e.g.:

   ```
   sudo nano /etc/samba/smb.conf
   ```

   At the bottom of the file, add the following lines. The `YOUR_DIRECTORY_PATH` bit must be replaced with the path to the directory you want to share e.g. `/home/me/Projects`.

   ```
   [fileshare]
   path=YOUR_DIRECTORY_PATH
   writable=yes
   create mask=0775
   directory mask=0775
   public=no
   ```

1. Restart Samba.

   ```
   sudo systemctl restart smbd
   ```

1. Create a user for Samba access. The `YOUR_SAMBA_USERNAME` bit must be replaced by a username of your choice (it can be any that you would remember).

   ```
   sudo smbpasswd -a YOUR_SAMBA_USERNAME
   ```

   When prompted, enter a password of your choice (it can be any that you would remember) and retype it to confirm.

1. Connect to the Samba share.

   Find the IP address or host name of your Raspberry Pi:

   ```
   hostname -I
   ```

   The command will output an IP address (if there are multiple, try the first one), and using the IP address, you should now be able to access the directory you configured to share from another computer (refer to instructions relevant to your system) using the username and password for the user you created for Samba access in the previous step.

**References**

* Jeff Geerling, [HTGWA: Create a Samba (SMB) share on a Raspberry Pi](https://www.jeffgeerling.com/blog/2021/htgwa-create-samba-smb-share-on-raspberry-pi)

