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


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/74075bf9-04a8-47b3-b440-f036d978ef75)

3. **Add Public Keys to the Git Server**:
   - Each collaborator needs to copy the contents of their public key (`id_rsa.pub`) to the Git server.
 
	 
     - Copying the entire output.
     - Logging in to the Git server (e.g., GitHub, GitLab, Bitbucket) using a web browser.
	 
     - Navigating to the SSH keys section in their account settings.
     - Adding a new SSH key and pasting the copied public key.
	 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/803212d3-93af-442f-a326-3fcf447a76b3)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/b24a688d-bc8a-4d0a-a328-95df2e07a91a)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/a41f2aa4-b5ab-415c-b1fe-ecfa87cc6890)

	 
