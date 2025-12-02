# Windows Command Line

## Basic System Information

- `set`
  - Check your path from the command line
- `ver`
  - Check the version of the operating system
- `systeminfo`
  - Information about your system

## Network Troubleshooting

- `ipconfig`
  - Network information
    - IP Address
    - Subnet Mask
    - Default Gateway
- `ipconfig /all`
  - More network information than `ipconfig`
    - DNS Server
    - DHCP Status
- `ping`
  - `ping <target name>`
  - Send ICPM packet and wait for a response
- `tracert`
  - `tracert <target name>`
  - Traces the network route traversed to reach the target
- `nslookup`
  - `nslookup <target name>`
  - Looks up a host or domain and returns its IP address
- `netstat`
  - Displays current listening ports and network connections
  - `nestat` options
    - `-a`: Displays all established connections and listening ports
    - `-b`: Shows program associated with each listening port and established connection
    - `-o`: Displays the process id (PID) associated with the connection
    - `-n`: Uses numercial form for addresses and port numbers
  - You can combine all three 
    - `netstat -abon`

## Disk and file management

- `cd`
  - Change between directories (change directory)
- `dir`
  - List directory contents
- `dir /a`
  - Lists all hidden files
- `dir /s`
  - Lists all files in current directory and subdirectories
- `tree`
  - Visually display directories
- `mkdir`
  - `mkdir <directory name>`
  - Creates a new directoryclear
- `rmdir`
  - `rmdir <directory name>`
  - Removes(deletes) directory
- `type`
  - Displays text file contents
- `copy`
  - `copy file1.txt file2.txt`
  - Copies files from one location to another
- `move`
  - `move file1.txt ..`
  - Moves file from one location to another
- `del` or `erase`
  - `del <filename>`
  - Deletes file
- `chkdsk`
  - Checks disk and filesytem for errors or bad sectors
- `driverquery`
  - Displays list of device drivers
- `sfc /scnnow`
  - Scans system files for any corrupt files and repairs if possibe

## Task and Process Management

- `tasklist`
  - Displays running tasks
- `taskkill`
  - `taskkill /PID <target_pid>`
- `shutdown /r`
  - Restart a computer
- `shutdown /s`
  - Shutdown a computer
- `shutdown /a`
  - Shutdown a scheduled shutdown