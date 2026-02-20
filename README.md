DAY 1 – DEVOPS SPRINT

Objective: Install Ubuntu VM. Create non-root user. Install git, docker,
python. Generate SSH key.

Notes: - Work independently before seeking help. - Document what you
learn. - Push changes to GitHub.

Downloaded and installed VMware
Downloaded Ubuntu ISO
VM created

created nonroot user, had to add them to sudo and docker group:
sudo adduser ofcs-nonroot
sudo usermod -aG sudo ofcs-nonroot
sudo usermod -aG docker ofcs-nonroot

Installed Docker using the instructions on this KB
https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

check if docker is running with this command
https://linuxconfig.org/check-if-docker-is-running-linux-commands

Installed python (sudo apt install python3.  python3 --version comes back with Python 3.12.3)
checking where python is running from 
https://superuser.com/questions/582509/determine-where-python-is-running-from-in-linux
which python3

Generated SSH keys using the following KBs
Generating a new SSH key and adding it to the ssh-agent
https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux
Adding sshkey to GitHub account
https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account

Questions for understanding:

what user group allows running docker without sudo?
the "docker" group

where does docker run from
/etc/apt/sources.list.d/docker.sources <-- this is very important to know, start documenting better during configuration

how can you verify if docker is running?
docker --version
docker info
docker run hello-world

how can you tell where python is running from
which python3
/usr/bin/python3

where do your sshkeys live both public and private
i did document this with a screenshot
private - /home/ofcs/.ssh/id_ed25519
public - /home/ofcs/.ssh/id_ed25519.pub

committing to github --
first I had to make sure that github knew who I was, especially since I initially configured all of this from root
git config --global user.name "Your Real Name"
git config --global user.email "your_github_email@example.com"

confirm
git config --global --list

committing
git add .
git commit -m "Name of the commit itself"

creating and using a branch
git branch to see what branch I'm currently in

git checkout -b [new branch name]

git branch to confirm successful creation

once successfully created, commit changes

git add .
git commit -m "commit name"

then merge back into main

git checkout main
git merge "branch name"

confirm changes
git log --oneline --graph

push to github.com

git push -u origin [branch name]

DO THIS EVERY TIME there is a clear separation between the work you did and the work you're doing whether that means every day or multiple times throughout the day if the subject matter changes in a logical way.

Last item for the day -- remember
git commit is committing the change to the LOCAL repository for the branch you select
git push is pushing those commits from your LOCAL repository up to github.com

don't forget to do both!
