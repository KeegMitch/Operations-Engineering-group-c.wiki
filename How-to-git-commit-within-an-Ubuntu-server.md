Make sure you setup your SSH key for each team member [here](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Setup-Users-for-Github-Repo)
1. **Set Your Git Username and Email**:
   - Run the following commands to set your Git username and email address:
     ```bash
     git config --global user.name "Your Name"
     git config --global user.email "your.email@example.com"
     ```
   - Replace `"Your Name"` with your actual name and `"your.email@example.com"` with your actual email address associated with your GitHub account.

2. **Verify Your Git Configuration**:
   - You can verify that your Git configuration is set correctly by running:
     ```bash
     git config --global --list
     ```
     Ensure that your name and email address are listed correctly in the output.


3. **Start SSH Agent**: 
   - Start the SSH agent using the following command:
     ```bash
     eval "$(ssh-agent -s)"
     ```
   - This command starts the SSH agent and prints the necessary environment variables to set up SSH authentication.

4. **Add SSH Key to SSH Agent**:
   - After starting the SSH agent, add your SSH key to it using the following command:
     ```bash
     ssh-add ~/.ssh/yourname_id_rsa
     ```
 
5. **Check SSH Agent Status**:
   - Verify that the SSH key is added to the SSH agent by running:
     ```bash
     ssh-add -l
     ```
   - You should see the fingerprint of the SSH key listed.

6. **Verify SSH Configuration/Issues**:
   - Double-check your SSH configuration file (`~/.ssh/config`) for any misconfigurations that may be causing issues with the SSH agent.
   - Restart SSH agent if necessary with command from step 1.

7. **Check SSH Agent Socket**:
   - Ensure that the SSH agent socket (`$SSH_AUTH_SOCK`) is set correctly. You can verify this by running:
     ```bash
     echo $SSH_AUTH_SOCK
     ```
   - The output should show the path to the SSH agent socket.
8. **Commit and push changes to the repo**

	- `cd` into your repo name and copy files into it, the do the following:

	```
	git add .
	git commit -m "add files"
        eval "$(ssh-agent -s)"
	ssh-add ~/.ssh/yourname_id_rsa
	git push
	```
The SSH part is important if you have more than one SSH key within the group, you have to specify which one before pushing changes