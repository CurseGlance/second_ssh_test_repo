1. Create keypair in ~/.ssh
	- ssh-keygen -t rsa -b 4096 -C "<email@address.com>"
	- keypair name = CG-generated-keypair
	- No passphrase
2. cat the public key to copy the key
	- cat <keyname>.pub
3. go to GitHub/Settings/SSH keys, add key with no leading/trailing whitespace
4. kick off a process to persist throughout the bash session
	- eval `ssh-agent -s`
5. Add the ssh entity
	- ssh -T git@github.com
6. Navigate to where the repo needs to be cloned
7. Create a new directory for the repo with a README.md
8. Git init, and add the changes
9. Create a new repository from GitHub
	- Private, no README.md, no .gitignore
10.Follow the repo push commands
	- git remote add origin git@github.com:CurseGlance/second_ssh_test_repo.git
	- git branch -M main
	- git push -u origin main