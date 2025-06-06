This page covers commonly performed tasks. For full user guide and documentation, see [GitHub Docs](https://docs.github.com/).

<br />

## Connecting to GitHub with SSH

Using SSH, connect to your GitHub account without the need to give username and password each time you push changes to the remote repository.

1. [Generate a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

1. [Add the new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

1. Verify SSH connection.

   Open Terminal, and run the following command:

   ```
   ssh -T git@github.com
   ```

   Respond **yes** when asked **Are you sure you want to continue connecting (yes/no/[fingerprint])?** and if successfully connected, it should print:

   ```
   Hi kunika! You've successfully authenticated, but GitHub does not provide shell access.
   ```
