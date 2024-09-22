AutoDock Vina, along with several other key scientific and computational tools, has a well-known issue that compromise its installation on Windows. To address this limitation, Windows Subsystem for Linux (WSL) allows users to run a Linux environment directly on Windows, enabling the installation of these dependencies without the need for a full Linux installation. This guide will help you install WSL and set up Anaconda to manage your environments and dependencies efficiently.

## 1. Installing WSL

### Step 1: Enable WSL

1. Open **PowerShell** as Administrator.
2. Run the following command to enable WSL and install the default version (WSL 2):

```bash
wsl --install
```

3. After the installation completes, restart your computer.

> **Note**: This command installs Ubuntu by default. You can install a different Linux distribution from the Microsoft Store if needed.

### Step 2: Launch WSL

1. After reboot, open the **Start Menu** and search for **Ubuntu** (or the Linux distribution you installed).
2. Click on it to launch.
3. Complete the initial setup by creating a username and password for the Linux environment.

## 2. Installing Anaconda on WSL

### Step 1: Update the package lists

Run the following commands to update the package lists and ensure everything is up-to-date:

```bash
sudo apt update && sudo apt upgrade -y
```

### Step 2: Download the Anaconda installer

Use `wget` to download the Anaconda installer script from the official Anaconda website:

```bash
wget https://repo.anaconda.com/archive/Anaconda3-2024.06-1-Linux-x86_64.sh
```

Make sure to replace the version number (`2024.06-1`) with the latest one available on the [Anaconda repo archive](https://repo.anaconda.com/archive/).

### Step 3: Run the installer

Once the script is downloaded, run the installer using the following command:

```bash
bash Anaconda3-2023.07-Linux-x86_64.sh
```

- Press `Enter` to review the license agreement, then type `yes` to accept.
- Choose the installation directory or press `Enter` to use the default path.

### Step 4: Activate Anaconda

After the installation completes, activate Anaconda by running:

```bash
source ~/.bashrc
```

You can now use the `conda` command to manage environments and packages.

### Step 5: Test the installation

Verify that Anaconda is working correctly by running:

```bash
conda --version
```

This should return the version number of Anaconda. If it's working, congratulations ! Now you have WSL installed with Anaconda, and you can follow the normal setup tutorial. If not, you should have this error in your terminal (or something similar) : 

```bash
conda: command not found
```

Then, open `.bashrc` using a text editor like nano (you can also use VS Code at any moment by entering `code .`)

```bash
nano ~/.bashrc
```

Scroll to the end of the file and add the following lines :

```bash
# Add Anaconda to PATH
export PATH="/home/your-username/anaconda3/bin:$PATH"
```

Make sure to replace `/home/your-username/anaconda3/` with the correct path if your Anaconda is installed elsewhere. When it's done : 
1. Save and exit (in nano, press `CTRL` + `X` to do so). 
2. It will ask if you want to save the changes, press `Y` for yes, and then press `Enter`. 
3. You can now reload the `.bashrc` file to apply the changes by going back to step 4.