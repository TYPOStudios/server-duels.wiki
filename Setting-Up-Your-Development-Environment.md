This wiki page is for developers contributing to Server Duels. This is a guide for how developers should set up their development environments and what tools they need to have installed in order to contribute to this project.

# Prerequisites

First thing's first, contributing to Server Duels will be easiest on a Linux machine. Though it is possible over a Windows or Mac computer, there will be no Wiki pages giving guidance on how to contribute with one. If you are using a Windows machine, take advantage of the Windows Subsystem for Linux (WSL) they offer and contribute to Server Duels on that. 

[Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)

External technologies required for Server Duels development include the following...

```
python3
```

A future bash script will be included in the repository to easily install these external technology dependencies.

Lastly, you will need configured SSH key on your GitHub account in order to properly clone the Server Duels repository onto your Linux machine. If you are working in Windows, you can utilize the HTTPS link to clone the repository.

[Set Up an SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

# Setup

A future bash script will be included in the repository that developers can run to automate all setup on Linux machines, but right now manual setup is required.

1. Create a `dev` directory in your `/home/$USER` directory if you do not already own one.

```
cd ~
mkdir dev
```

2. Clone the Server Duels repository into your `dev` directory.

```
cd /home/$USER/dev
git clone git@github.com:vlondon2/server-duels.git server-duels
```

3. For support of future bash script automation, update your `.bashrc` file with your preferred text editor. (I will use `nano` for this example since it's automatically installed on most Linux machines)

```
sudo nano /home/$USER/.bashrc (You will be prompted for the machine's password since we are opening the file with root permissions (sudo))
```

4. Add the following values to the bottom of your `.bashrc` file

```
#Server Duels Environment Variables
export DEV_DIR=/home/$USER/dev
export SERVER_DUELS_DIR=$DEV_DIR/server-duels
```

5. Refresh your terminal so that it knows about these new environment variables.

```
source /home/$USER/.bashrc
```
