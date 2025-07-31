[🏠 Home](https://github.com/Arseni1919/Learning_ROS2/wiki/Home)

# Linux Tips

A collection of useful commands and tips for working with Linux.

## File and Directory Management

### Viewing Directory Trees
To display the directory structure as a tree:
```bash
tree -L 2
```
- `-L 2`: Limits the depth to 2 levels.
- `--prune`: Hides empty folders.

### Checking Disk Space
To see how much space the current directory is using:
```bash
df
```

### Moving and Copying Files
The syntax for `mv` (move) and `cp` (copy) is the same. The first argument is the source, and the second is the destination.
```bash
# Move a file to the parent directory's "Folder"
mv file.png ../Folder

# Copy a file to the parent directory's "Folder"
cp file.png ../Folder
```

### Opening Files and Directories
To open a directory (or file) with the default application:
```bash
open ~/ros2_ws/
```

### Opening Files with Administrator Permissions
To open the file manager with root privileges (be careful!):
```bash
sudo nautilus
```

### Removing Files
To permanently delete a file:
```bash
rm filename.txt
```

## Permissions

### Making a File Executable
To grant a file execute permissions, allowing it to be run as a script:
```bash
chmod +x filename.py
```

## System Management

### Shutting Down or Restarting
```bash
# Power off the computer
sudo poweroff

# Reboot the computer
sudo reboot
```

### System Resource Monitoring
To check system statistics like CPU and memory usage in real-time:
```bash
htop
```

### Cleaning APT Cache
To see what will be cleaned from the APT package cache:
```bash
sudo apt-get -s clean
```
To perform the cleaning and free up space:
```bash
sudo apt-get clean
```

## Terminal and Shell

### Editing the `.bashrc` File
The `.bashrc` file, located in your home directory, contains shell configurations. To edit it:
```bash
gedit ~/.bashrc
```

### Searching Command History
To search for a previously used command in your terminal history:
Press `Ctrl + R` and start typing the search term.

### Understanding the `PATH` Variable
The colon (`:`) is used as a delimiter to concatenate (join) paths in environment variables like `PATH`.

This example prepends a new directory to the `PATH`, so the system will look in `/opt/ros/indigo/bin` first when searching for executables:
```bash
export PATH="/opt/ros/indigo/bin:$PATH"
```

---

[🏠 Home](https://github.com/Arseni1919/Learning_ROS2/wiki/Home)