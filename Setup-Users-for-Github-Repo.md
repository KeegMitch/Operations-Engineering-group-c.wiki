Work in progress page until this is figured out ...

1. **Generate SSH Key Pairs for Each User**:
   - On each collaborator's local computer:
     - Open a terminal or command prompt (CMD or Powershell running as admin if doing this on Windows).
     - Run the following command to generate an SSH key pair:
       ```
       ssh-keygen -t rsa -b 4096 -C "your.email@example.com" -f ~/.ssh/yourname_id_rsa
       ```
     - Replace `"your.email@example.com"` with the email address associated with the collaborator's Git account.
	 - Replace the "name" in the custom file path with your name. Used here to avoid overwriting the ssh key
     - When prompted, optionally provide a secure passphrase to protect the private key. Press Enter to leave it blank for no passphrase.

2. **Save Private Keys Securely**:
   - After generating the SSH key pair, the private key (`id_rsa`) will be saved in the user's home directory (`~/.ssh/` directory) on their local computer.
   - It's crucial to keep the private key secure and not share it with anyone.


3. **Add Public Keys to the Github Profile**:
   - Each collaborator needs to copy the contents of their public key (`yourname_id_rsa.pub`) to the Git server.
     - They can do this by viewing the file using:  `cat ~/.ssh/yourname_id_rsa.pub`
     - Copying the entire output.
     - Logging in to the Git server (e.g., GitHub, GitLab, Bitbucket) using a web browser. 
     - Navigating to the SSH keys section in their account settings.
     - Adding a new SSH key and pasting the copied public key output earlier.
	 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/803212d3-93af-442f-a326-3fcf447a76b3)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/b24a688d-bc8a-4d0a-a328-95df2e07a91a)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/a41f2aa4-b5ab-415c-b1fe-ecfa87cc6890)

4. **Check SSH Configuration on Ubuntu**:
   - Open the SSH server configuration file in a text editor. This file is located at `/etc/ssh/sshd_config`.
     ```bash
     sudo nano /etc/ssh/sshd_config
     ```
	 or
	 
     ```bash
     sudo vim /etc/ssh/sshd_config
     ```
	 
   - Ensure that the following settings are enabled and uncommented:
     ```
     PubkeyAuthentication yes
     AuthorizedKeysFile      .ssh/authorized_keys
     ```
   - Save the changes and exit the text editor.

5. **Set Permissions** (Optional but Recommended):
   - Set the permissions of the `.ssh` directory to `700` (read, write, and execute by the owner only):
     ```bash
     chmod 700 ~/.ssh
     ```
   - Set the permissions of the public key files (`.pub`) to `644` (read/write by owner, read-only for group and others):
     ```bash
     chmod 644 ~/.ssh/*.pub
     ```

6. **Add Public Keys to Authorized Keys**:
   - Append the contents of each user's public key file (`id_rsa.pub`) to the `authorized_keys` file in the `.ssh` directory:
     ```bash
     cat ~/.ssh/yourname1_id_rsa.pub >> ~/.ssh/authorized_keys
     ```
     ```bash
     cat ~/.ssh/person2_id_rsa.pub >> ~/.ssh/authorized_keys
     ```
   - Repeat this step for each user, appending their respective public key to the `authorized_keys` file.

7. **Restart SSH Service**:
  - Restart the SSH service to apply the changes to the configuration:
     ```bash
     sudo systemctl restart ssh
     ```
8. **Authenticate with Your Own SSH Key**:
   - Use the following command to authenticate with GitHub using your own SSH key:
     ```bash
     ssh -i /home/group-c/.ssh/yourname_id_rsa git@github.com
     ```
     Replace `/home/group-c/.ssh/yourname_id_rsa` with the path to your SSH private key file.
	 This command explicitly specifies the private key to use (`yourname_id_rsa`) for authentication when connecting to the GitHub server (`git@github.com`) via SSH.
	 - Clone the repo if it's not already cloned
9. Clone the repo using the SSH url
10. You can now make changes to your git repo [here](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/How-to-git-commit-within-an-Ubuntu-server)	 
